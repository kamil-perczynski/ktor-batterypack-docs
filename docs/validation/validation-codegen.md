# Validation Codegen

`ktor-batterypack-validation-ksp` is a KSP processor that generates validators from annotated interfaces. You put Jakarta constraint annotations on your DTOs and declare an interface. At compile time, the processor writes the implementation, which checks every property, walks nested objects, lists, maps and subtypes, and collects structured errors.

It makes these things easy:

- **Jakarta annotations as checks, without reflection**: `@NotBlank`, `@Size` or `@Past` become plain function calls in generated Kotlin code,
- **validating raw JSON before deserialization**: wrong types, malformed dates, unknown enum values and missing required fields become field errors instead of Jackson exceptions,
- **whole object graphs**: nested objects, lists, maps, and sealed or `@JsonSubTypes` hierarchies are validated without extra code,
- **mistakes caught by the build**: a constraint on a type it can't check, or a property type the processor can't read, fails compilation and points at the property.

The generated code calls the runtime from [Validation](/validation/validation) (`ValidationCall`, `Constraints`, `JsonTypeChecks`). [JsonBinder](/core/request-binding) runs JSON validators on request bodies, and the [OpenAPI Generator](/core/openapi-generator) can produce the annotated DTOs. This isn't Hibernate Validator: the annotations are read once, at compile time, and `jakarta.validation-api` is only needed for the annotation classes.

What it deliberately doesn't do: use the `message` or `groups` attributes of an annotation (see [Supported constraints](#supported-constraints)), express rules that span several fields, or check business rules. Those go into [manual checks](/validation/validation-codegen-advanced#manual-checks-add-and-replace).

## Setup

The [Gradle plugin](/gradle-plugin/) applies KSP, so you only add the dependencies:

```kotlin
dependencies {
    implementation(batterypackLibs.ktor.batterypack.validation)
    implementation(batterypackLibs.ktor.batterypack.annotations)  // @Validator, @JsonValidator
    implementation(batterypackLibs.jakarta.validation.api)        // @NotBlank, @Size, ...
    ksp(batterypackLibs.ktor.batterypack.validation.ksp)
}
```

Without the Gradle plugin, apply KSP yourself with `alias(batterypackLibs.plugins.ksp)`.

For every annotated interface, the processor writes one class named `{InterfaceName}Impl` into the same package, under `build/generated/ksp/main/kotlin`.

## Two modes

| | `@Validator` | `@JsonValidator` |
|---|---|---|
| **Validates** | a deserialized Kotlin object | a `JsonNode`, before deserialization |
| **Entry function** | `fun validate(dto: T): ValidationResult<T>` | `@ValidationParamType(T::class) fun validate(json: JsonNode): ValidationResult<JsonNode>` |
| **Constraint source** | Jakarta annotations on `T` | the same annotations on `T` |
| **Use it for** | objects you build or load yourself, configuration | request bodies and query parameters |

Both modes read the constraints from the same DTO. What differs is the value the generated code checks.

For request bodies, use JSON mode. A typed validator only sees what Jackson managed to build: a string in an `Int` field, or a malformed date, fails in Jackson before your validator runs, and the client gets Jackson's error instead of a field error.

## The simplest working usage: `@Validator`

Annotate the DTO and declare an interface:

```kotlin
import io.github.ktor_batterypack.annotation.Validator
import io.github.ktor_batterypack.validation.ValidationResult
import jakarta.validation.constraints.NotBlank
import jakarta.validation.constraints.Pattern

data class Address(
    @field:NotBlank
    @field:Pattern(regexp = "\\d{2}-\\d{3}")
    val zipCode: String,
)

@Validator
interface AddressValidator {
    fun validate(address: Address): ValidationResult<Address>
}
```

KSP generates `AddressValidatorImpl`:

```kotlin
@Generated
public class AddressValidatorImpl(
    private val clock: Clock = Clock.systemDefaultZone(),
) : AddressValidator {
    override fun validate(address: Address): ValidationResult<Address> {
        val call = ValidationCall(clock = clock)
        validateAddress(address, call)
        val errors = call.finishObject()
        return if (errors != null) ValidationResult.invalid(address, errors) else ValidationResult.valid(address)
    }

    private fun validateAddress(address: Address?, call: ValidationCall) {
        if (address == null) return
        address.zipCode?.let {
            Constraints.checkNotBlank("zipCode", it, call)
            Constraints.checkPattern("zipCode", it, call, regexp = "\\d{2}-\\d{3}")
        }
    }
}
```

Use it directly:

```kotlin
val address = AddressValidatorImpl().validate(input).check()  // throws ValidationException when invalid
```

The `clock` parameter is what temporal constraints compare against (see [The clock](/validation/validation-codegen-advanced#the-clock)). An uncaught `ValidationException` becomes a `400` through the core [exception handler](/core/exceptions#the-built-in-mappings).

An entry function takes exactly one parameter and returns `ValidationResult` of the same type. Its name is up to you. An interface can declare several entry functions, and they all end up in the same `Impl` class. Any other abstract function shape fails the build:

```
Function `check` must be declared as `fun check(value: T): ValidationResult<T>` or `fun validateT(value: T?, call: ValidationCall)`
```

## The recommended usage: `@JsonValidator` with `JsonBinder`

A JSON validator's parameter is a `JsonNode`, so the processor can't tell from the signature which DTO to read the constraints from. `@ValidationParamType` names it:

```kotlin
import io.github.ktor_batterypack.annotation.JsonValidator
import io.github.ktor_batterypack.validation.ValidationParamType
import io.github.ktor_batterypack.validation.ValidationResult
import tools.jackson.databind.JsonNode

@JsonValidator
interface UserApiValidator {

    companion object : UserApiValidator by UserApiValidatorImpl()

    @ValidationParamType(UserCreate::class)
    fun validateUserCreate(userCreate: JsonNode): ValidationResult<JsonNode>
}
```

The companion object delegates to the generated class, so the validator is callable as `UserApiValidator.validateUserCreate(json)` without creating an instance. In a controller, hand the function to `JsonBinder`, which validates the body and converts it to the DTO only when it's valid:

```kotlin
post("/users") {
    val userCreate = jsonBinder.bindBody<UserCreate>(call, UserApiValidator::validateUserCreate)
    call.respond(HttpStatusCode.Created, userService.create(userCreate))
}
```

The companion delegation works only for validators without constructor parameters. A validator with [injected dependencies](/validation/validation-codegen-advanced#injected-dependencies-and-suspend-checks) is created where its dependencies are available, for example as a Koin bean.

### What JSON mode adds

A JSON validator checks the JSON types and formats before the constraints. For this payload:

```json
{
  "title": " ",
  "count": 1.5,
  "id": "not-a-uuid",
  "day": "2024-13-45",
  "status": "UNKNOWN",
  "labels": ["a", "b", "c"]
}
```

against a DTO with `@NotBlank val title: String`, `val count: Int`, `val id: UUID`, `val day: LocalDate?`, `val status: Status?` (an enum of `ACTIVE` and `BLOCKED`) and `@Size(max = 2) val labels: List<String>?`, the validator reports:

```json
{
  "title": [{ "constraint": "NotBlank" }],
  "count": [{ "constraint": "Type", "message": "Expected integer" }],
  "id": [{ "constraint": "Format", "message": "Must be a valid UUID" }],
  "day": [{ "constraint": "Format", "message": "Must be a valid local date" }],
  "status": [{ "constraint": "EnumValues", "message": "Allowed values are: [ACTIVE, BLOCKED]" }],
  "labels": { "errors": [{ "constraint": "Size", "message": "Must have size between [0, 2]" }], "items": [null, null, null] }
}
```

JSON validators can read `String`, `Int`, `Long`, `Float`, `Double`, `Boolean`, `BigDecimal`, `UUID`, `LocalDate`, `LocalDateTime`, `LocalTime`, `OffsetDateTime`, `Instant` and enums. A property of another scalar type, such as `Short`, `BigInteger`, `ZonedDateTime` or `URI`, fails the build:

```
Property `Link.target` has type `java.net.URI`, which a @JsonValidator cannot read from JSON
```

### Required properties and `null`

Kotlin nullability decides which values are required. A typed validator only sees deserialized objects, so a non-null type can't hold `null` there:

| Declaration | Typed mode | JSON mode |
|-------------|------------|-----------|
| `@NotNull`, `@NotBlank` or `@NotEmpty` on any property | `null` is rejected | `null` or missing is rejected |
| `@NotNull` on the type: `val x: @NotNull String?` | `null` is rejected | `null` or missing is rejected |
| non-null type without a default: `val x: String` | not applicable | `null` or missing is rejected |
| non-null type with a default: `val x: String = "a"` | not applicable | missing is accepted |
| nullable type: `val x: String?` | `null` is accepted | `null` or missing is accepted |

A rejected `null` is always reported as `{"constraint": "NotNull", "message": "Must not be null"}`, whichever annotation required the value. All other constraints run only when the value is present. The same rules apply to list items and map values: `List<String?>` accepts `null` items, `List<String>` rejects them.

JSON mode doesn't reject an explicit `null` for a non-null property that has a default. How Jackson deserializes such a payload depends on its configuration, for example `KotlinFeature.NullIsSameAsDefault`.

## Supported constraints

The processor recognizes these Jakarta annotations, on these types:

| Annotation | Types |
|------------|-------|
| `@NotNull`, `@Null` | any |
| `@NotBlank` | `String` |
| `@NotEmpty`, `@Size` | `String`, collections, arrays, maps |
| `@Min`, `@Max`, `@Positive`, `@PositiveOrZero`, `@Negative`, `@NegativeOrZero` | `Byte`, `Short`, `Int`, `Long`, `Float`, `Double`, `BigInteger`, `BigDecimal` |
| `@DecimalMin`, `@DecimalMax`, `@Digits` | the same numbers and `String` |
| `@Past`, `@PastOrPresent`, `@Future`, `@FutureOrPresent` | `Date`, `Calendar`, `Instant`, `LocalDate`, `LocalDateTime`, `LocalTime`, `MonthDay`, `OffsetDateTime`, `OffsetTime`, `Year`, `YearMonth`, `ZonedDateTime`, `java.time.chrono` dates |
| `@Pattern`, `@Email` | `String` |
| `@AssertTrue`, `@AssertFalse` | `Boolean` |

Each annotation becomes a call to `Constraints.check{AnnotationSimpleName}`, with the annotation's attributes as named arguments: `@Size(min = 2, max = 100)` becomes `Constraints.checkSize("name", it, call, min = 2, max = 100)`. In JSON mode, `@Size` and `@NotEmpty` on lists and maps call `JsonConstraints` instead. These are the same functions you can call by hand (see [Constraint helpers](/validation/validation#constraint-helpers)). The list isn't fixed: [custom constraint descriptors](/validation/validation-codegen-advanced#custom-constraint-descriptors) add your own annotations.

A constraint on a type it doesn't support fails the build:

```
Constraint @NotBlank cannot be applied to property `Profile.age` of type `kotlin.Int`. Supported types: kotlin.String
```

**Four attributes are never used: `message`, `groups`, `payload` and `flags`.** The consequences:

- errors always carry the built-in messages, and `@Size(message = "Too long")` has no effect,
- every constraint applies on every validation, so constraints meant for one validation group apply everywhere,
- `@Pattern(flags = [Pattern.Flag.CASE_INSENSITIVE])` is case-sensitive; write `(?i)` into the pattern instead.

`@Email`'s `regexp` is passed but [not used](/validation/validation#constraint-helpers) either.

**A constraint the processor doesn't know is skipped with a warning.** That covers annotations from `jakarta.validation.constraints` without a descriptor, and any annotation meta-annotated with `@Constraint`, such as Hibernate Validator's `@URL`:

```
w: [ksp] Constraint @Even on property `Counter.value` is not supported and is ignored. Describe it in a constraints descriptor (ktor.validation.constraint.dir)
```

The build passes, and the property isn't checked. Set the KSP option `ktor.validation.strict` to make it an error:

```kotlin
ksp {
    arg("ktor.validation.strict", "true")
}
```

### Where annotations are read

Constraints are collected from the property, its getter, its backing field and the matching constructor parameter, so `@field:`, `@get:`, `@param:` and bare annotations all apply. Repeated annotations and their containers (`@Pattern.List(...)`) all apply, in declaration order.

Constraints on type arguments check items and map values:

```kotlin
@field:NotEmpty
val creditCards: List<@NotBlank @Pattern(regexp = "^\\d{16}$") String> = emptyList()
```

A property that overrides another inherits its constraints. `@get:NotBlank val name: String` on an interface also applies to `Cat.name`. An annotation of the same type on the override replaces the inherited one.

### Which properties are validated

- Public properties with a backing field, including inherited ones, and abstract properties of interfaces and abstract classes. Computed properties, such as `val isAdult get() = age >= 18`, are skipped.
- Nested objects at any depth. Types from `java.*`, `javax.*`, `jakarta.*`, `kotlin.*` and `kotlinx.*` count as values, and the processor doesn't look inside them.
- Collections, arrays and maps, item by item (map values for maps). Primitive arrays such as `IntArray` count as values.
- Typealiases are expanded, so `typealias Email = String` behaves like `String`.
- In JSON mode, properties annotated with `@JsonIgnore` are skipped.

Enums: JSON validators report a value that matches no entry as `EnumValues`. Typed validators accept every entry.

## JSON property names

JSON validators look properties up by their JSON name and report errors under it:

1. `@JsonProperty("first_name")` on the property, field, getter or constructor parameter wins.
2. Otherwise, the KSP option `ktor.validation.json.naming` translates the Kotlin name.
3. Otherwise, the Kotlin name is used.

```kotlin
ksp {
    arg("ktor.validation.json.naming", "SNAKE_CASE")
}
```

The supported values are Jackson's `PropertyNamingStrategies` constants: `LOWER_CAMEL_CASE`, `UPPER_CAMEL_CASE`, `SNAKE_CASE`, `UPPER_SNAKE_CASE`, `LOWER_CASE`, `KEBAB_CASE` and `LOWER_DOT_CASE`. Any other value fails the build. Use the same strategy as the `JsonMapper` that deserializes the payload. Otherwise the validator looks for `firstName` while Jackson reads `first_name`, and every required property is reported as missing.

Typed validators always report errors under the Kotlin property name.

## Error output shape

Errors mirror the shape of the input:

```json
{
  "name": [{ "constraint": "NotBlank" }],
  "address": {
    "zipCode": [{ "constraint": "Pattern", "message": "Must match \\d{2}-\\d{3}" }]
  },
  "tags": {
    "errors": [{ "constraint": "Size", "message": "Must have size between [1, 3]" }],
    "items": [null, { "$": [{ "constraint": "NotBlank" }] }]
  },
  "labels": {
    "$": [{ "constraint": "Size", "message": "Must have size between [0, 1]" }],
    "en": { "$": [{ "constraint": "NotBlank" }] }
  }
}
```

- A scalar property maps to a list of errors.
- A nested object maps to an object keyed by property name.
- A list maps to `errors`, the constraints on the list itself, and `items`, one entry per item, `null` for a valid item.
- Constraints on a map or a nested object, and errors on scalar list items or map values, are reported under `$`.

## Build diagnostics

The processor reports problems as compiler errors that point at the interface, function or property at fault, and doesn't generate that validator. Other validators in the module are still generated. Besides the messages above, it fails the build for:

- a JSON function without `@ValidationParamType`,
- property types it can't resolve, such as type parameters or star projections,
- unsupported polymorphic mappings and subtypes (see [Polymorphic types](/validation/validation-codegen-advanced#polymorphic-types)),
- invalid injected properties and missing `suspend` modifiers (see [Injected dependencies](/validation/validation-codegen-advanced#injected-dependencies-and-suspend-checks)).

The processor runs in every KSP round. When a DTO refers to a type that another processor generates in a later round, the validator is generated once the type exists. A type that's still unresolved when processing ends fails the build with two errors:

```
Property `Shipment.carrier` has unresolved type `Carrier`
Could not generate a validator for fixture.missing.CarrierValidator: some of its types could not be resolved
```

## Overriding generated validation

Generated functions check one value at a time. For rules across several fields, object-level checks, dispatch on a discriminator, checks that need a repository, or your own constraint annotations, see [Advanced Validation Codegen](/validation/validation-codegen-advanced).

## Security notes

- **Unknown constraints are skipped by default.** A constraint the processor has no descriptor for is only a warning, so a field you believe is validated may not be. Set `ktor.validation.strict` to `true`, at least in CI.
- **Validate request bodies in JSON mode.** A typed validator runs after deserialization, so it can't turn malformed input into field errors. Its checks only start once Jackson has accepted the payload.
- **Constraints aren't grouped.** Since `groups` is ignored, a constraint meant only for, say, an update request applies to every request validated against that DTO. Use separate DTOs instead.
- **JSON validators accept only known type ids.** Polymorphic payloads are checked against the subtypes your code declares, and class-name type ids (`JsonTypeInfo.Id.CLASS`) aren't supported, which is the setting you shouldn't use for untrusted input anyway.

## See also

- [Validation](/validation/validation): the runtime (`ValidationCall`, constraint helpers, JSON readers)
- [Advanced Validation Codegen](/validation/validation-codegen-advanced): manual checks, polymorphic types, injected dependencies, custom constraints
- [Request Binding](/core/request-binding): running JSON validators on requests
