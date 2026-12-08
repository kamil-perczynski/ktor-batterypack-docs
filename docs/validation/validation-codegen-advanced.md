# Advanced Validation Codegen

Jakarta annotations validate one value at a time. This page covers what they can't reach: manual checks that add to or replace generated validation, polymorphic types, validators that need a repository or another service, the clock, and custom constraint annotations.

You want to read this page when you want to:

- check a rule that spans several fields, or the object as a whole,
- validate a sealed hierarchy, or dispatch on a discriminator yourself,
- look something up while validating, such as whether an email is already taken,
- teach the processor your own constraint annotation.

It assumes the basics from [Validation Codegen](/validation/validation-codegen).

## Manual checks: add and replace

Any public function with a body in a validator interface that has the shape `fun name(value: T?, call: ValidationCall)` is a manual check. Its name decides what it does:

- **Add.** Under any name other than the generated one, it runs *after* the generated checks of `T`, wherever `T` is validated, and reports into the same `ValidationCall`.
- **Replace.** Named like the function the processor would generate for `T`, `validate` plus the type's simple name (`validateAddress`), it replaces the generated validation of `T`. Your body is the only validation that runs for it.

In JSON mode, annotate the function with `@ValidationParamType(T::class)` and take an `ObjectNode?` instead of `T?`. Functions with other shapes are ignored, so an interface can hold helpers of any shape.

### Adding a check

A typed validator that rejects two identical address lines:

```kotlin
@Validator
interface PersonValidator {

    fun validate(person: Person): ValidationResult<Person>

    fun checkAddressLines(address: Address?, call: ValidationCall) {
        if (address == null) return
        if (address.addressLine1.isNotBlank() && address.addressLine1 == address.addressLine2) {
            call.propertyError("addressLine1", SingleConstraintError("AddressLineUnique", "Address lines must be unique"))
        }
    }
}
```

The generated `validateAddress` runs the annotation checks on every `Address` in the graph, then calls `checkAddressLines`. The error lands under the address it belongs to: `{"address": {"addressLine1": [...]}}`. Add checks are only called with a present value, so the parameter may also be declared non-null, as in the next example.

### Cross-field rules in JSON mode

In a JSON validator, the check reads the values it compares with [`JsonTypeChecks`](/validation/validation#jsontypechecks):

```kotlin
@JsonValidator
interface JsonInvoiceCreateValidator {

    @ValidationParamType(InvoiceCreate::class)
    fun validateInvoiceCreate(invoiceCreate: JsonNode): ValidationResult<JsonNode>

    @ValidationParamType(MeteringPointPosition::class)
    fun checkBillingPeriod(meteringPointPosition: ObjectNode, call: ValidationCall) {
        val from = JsonTypeChecks.checkLocalDate("billingPeriodFrom", meteringPointPosition)  // (1)
        val to = JsonTypeChecks.checkLocalDate("billingPeriodTo", meteringPointPosition)

        if (from != null && to != null && from.isAfter(to)) {
            call.propertyError("billingPeriodFrom", SingleConstraintError("TimeMath", "Billing period dates are incorrect"))
        }
    }
}
```

1. No `call` argument: a missing or malformed date is already reported by the generated checks, so the reader only returns the value or `null`, and the rule applies only when both dates are valid.

### Object-level errors

When a rule concerns the object as a whole, report it under `"$"`:

```kotlin
fun checkInvoiceCreate(invoiceCreate: InvoiceCreate?, call: ValidationCall) {
    if (invoiceCreate == null) return

    val types = listOf(invoiceCreate.party1, invoiceCreate.party2, invoiceCreate.party3).map { it?.type }
    if (ContractPartyType.BUYER !in types) {
        call.propertyError("$", SingleConstraintError("BuyerRequired", "Invoice must have a buyer party defined"))
    }
}
```

The error appears under `$` in the object's error map, after its field errors.

### Replacing generated validation

A replace function receives whatever the generated code would have received, including `null` for an absent nested value, so its parameter must be nullable. The name must be exactly the generated one. When a validator reaches two classes with the same simple name, the processor prefixes them with package segments, `validateBillingAddress` and `validateShippingAddress`, and a replacement must use that name.

**A misnamed replacement doesn't replace anything.** A function with a body under any other name is an add check, so it runs *after* the generated validation rather than in its place, and no error tells you. Only an abstract function with the wrong name fails the build:

```
Function `checkProfile` overrides the validation of `Profile` and must be named `validateProfile`
```

An empty body switches validation off for that type:

```kotlin
@ValidationParamType(Address::class)
fun validateAddress(address: ObjectNode?, call: ValidationCall) {
    // intentionally empty: Address isn't validated
}
```

No constraint on any `Address` field runs anywhere in this validator, and add checks for `Address` don't run either: they're attached to the generated function you replaced. Call them from your replacement if you still need them.

### Reusing a type's validation

An abstract function of the same shape, without a body and named after the type, is generated as a public function instead of a private one:

```kotlin
@Validator
interface InvoiceCreateValidator {
    fun validateInvoiceCreate(invoiceCreate: InvoiceCreate): ValidationResult<InvoiceCreate>

    fun validateInvoicePosition(invoicePosition: InvoicePosition?, call: ValidationCall)
}
```

Your own code, including a replace function, can then validate an `InvoicePosition` into an existing `ValidationCall`.

## Polymorphic types

A value is validated as its runtime subtype when its declared type is `sealed`, or lists its subtypes with `@JsonSubTypes`. You don't write the dispatch.

### Typed validators

Typed validators dispatch on the runtime class, the most specific subtypes first:

```kotlin
sealed interface Animal {
    @get:NotBlank
    val name: String
}

data class Cat(override val name: String, @field:NotBlank val favoritePrey: String) : Animal
data class Dog(override val name: String, @field:Min(0) val tricks: Int) : Animal
```

```kotlin
// generated
private fun validateAnimal(animal: Animal?, call: ValidationCall) {
    if (animal == null) return
    when (animal) {
        is Cat -> validateCat(animal, call)
        is Dog -> validateDog(animal, call)
    }
}
```

`Cat.name` inherits `@NotBlank` from `Animal`. When the dispatch can't cover every subtype, for an open or abstract type with `@JsonSubTypes`, an `else` branch validates the properties declared on the base type. An unlisted subtype gets at least those checks.

### JSON validators

JSON validators dispatch on the type id when the base type, or one of its supertypes, has `@JsonTypeInfo`:

```kotlin
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, include = JsonTypeInfo.As.PROPERTY, property = "kind")
sealed interface Animal

@JsonTypeName("CAT")
data class Cat(@field:NotBlank val favoritePrey: String) : Animal
```

- The candidate subtypes are the concrete classes reachable through `@JsonSubTypes` and sealed subclasses, at any depth.
- Type ids come from `@JsonSubTypes.Type(name = ..., names = [...])`, then `@JsonTypeName`, then Jackson's default: the class name without its package for `Id.NAME`, or the simple name for `Id.SIMPLE_NAME`.
- The type id property, `@type` unless `property` is set, is reported as `NotNull` when it's missing, `Type` when it isn't a string, and `EnumValues` when it matches no subtype. The subtype's properties are only checked once the id is known.
- `use = Id.NAME` and `Id.SIMPLE_NAME` are supported, with `include = As.PROPERTY` or `As.EXISTING_PROPERTY`. `use = Id.NONE` turns dispatch off.

An unknown id is reported with the allowed values:

```json
{ "star": { "kind": [{ "constraint": "EnumValues", "message": "Allowed values are: [CAT, DOG, Owl, PARROT]" }] } }
```

Mappings the processor can't validate fail the build:

```
@JsonTypeInfo(use = CLASS, include = PROPERTY) of `Shape` is not supported by a @JsonValidator
Type id "car" of `Vehicle` maps to both `Car` and `Van`
`Circle` is listed in @JsonSubTypes of `Plant` but does not extend it
Subtype `Crate` of `Box` has unsupported type `Crate<*>`
```

### Dispatching yourself

When the discriminator isn't a Jackson type id, for example an enum field that your code switches on, write the dispatch as a replace function and declare the per-subtype functions without a body:

```kotlin
@ValidationParamType(PersonIdentification::class)
fun validatePersonIdentification(personIdentification: ObjectNode?, call: ValidationCall) {
    if (personIdentification == null) return

    when (val type = JsonTypeChecks.checkString("type", personIdentification)) {
        ID_DOCUMENT_CHECK.name -> validateIdDocIdentification(personIdentification, call)
        LIVENESS_CHECK.name -> validateLivenessIdentification(personIdentification, call)
        else -> call.propertyError("type", SingleConstraintError("EnumConstant", "Unknown enum constant: '$type'"))
    }
}

@ValidationParamType(IdDocIdentification::class)
fun validateIdDocIdentification(idDocIdentification: ObjectNode?, call: ValidationCall)

@ValidationParamType(LivenessIdentification::class)
fun validateLivenessIdentification(livenessIdentification: ObjectNode?, call: ValidationCall)
```

The processor generates the two abstract functions from each subtype's annotations. The `else` branch matters: without it, an unknown discriminator value passes with no checks at all.

## Injected dependencies and suspend checks

Abstract `val` properties of a validator interface become constructor parameters of the generated class, in declaration order. Manual checks can use them, and they may be `suspend`:

```kotlin
@Validator
interface UserValidator {
    val userRepo: UserRepo

    suspend fun validate(user: UserCreate): ValidationResult<UserCreate>

    suspend fun checkEmail(user: UserCreate?, call: ValidationCall) {
        if (user != null && userRepo.existsByEmail(user.email)) {
            call.propertyError("email", SingleConstraintError("EmailTaken", "Email is already taken"))
        }
    }
}
```

```kotlin
// generated
public class UserValidatorImpl(
    override val userRepo: UserRepo,
    private val clock: Clock = Clock.systemDefaultZone(),
) : UserValidator
```

Such a validator can't be exposed through `companion object : UserValidator by UserValidatorImpl()`, because the companion has no `UserRepo` to pass. Create it where its dependencies are, for example as a Koin bean:

```kotlin
@Singleton
fun userValidator(userRepo: UserRepo): UserValidator = UserValidatorImpl(userRepo)
```

The rules:

- **An abstract `var` fails the build.** A constructor parameter can't be reassigned through the interface.
- **A `val clock: Clock` is special.** It's implemented by the generated `clock` parameter, which stays last and keeps its default. Any other type for a property named `clock` fails the build.
- **`suspend` spreads upwards.** A generated function becomes `suspend` when it reaches a suspend check, directly or through nested types, dispatch branches or list items. An entry function, or an abstract `validateX` function, that reaches one must be declared `suspend` itself:

  ```
  Function `validate` must be declared `suspend` because it calls suspend function `checkEmail`
  ```

- **Validation stays sequential.** Suspend checks run one after another, so errors keep their order. Five lookups cost five round-trips.

`JsonBinder.bindBody` is an inline function, so a suspend JSON validator works there through a lambda: `jsonBinder.bindBody<UserCreate>(call) { json -> userApiValidator.validateUserCreate(json) }`. A function reference such as `userApiValidator::validateUserCreate` doesn't compile for a suspend function.

## The clock

Temporal constraints compare against the generated validator's `clock`, `Clock.systemDefaultZone()` by default. Pass a fixed clock to test them, or a clock in your business time zone to validate local dates in it:

```kotlin
val validator = UserValidatorImpl(
    userRepo = userRepo,
    clock = Clock.fixed(Instant.parse("2026-01-01T00:00:00Z"), ZoneOffset.UTC),
)
```

Declare `val clock: Clock` on the interface to use the same clock in manual checks. Custom constraints read it from `call.clock`. Why the zone matters is explained on [Validation](/validation/validation#temporal-checks-and-the-clock).

## Custom constraint descriptors

The built-in constraints are described in a YAML file that maps each annotation to a check function. Your own annotations work the same way: write the annotation, the check, and a descriptor file, and point the processor at the directory.

### A custom constraint, step by step

The annotation:

```kotlin
package com.example.validation

@Constraint(validatedBy = [])  // jakarta.validation.Constraint, see below
@Target(AnnotationTarget.FIELD)
annotation class Even
```

The check, in an `object` so the generated code can call it as `EvenConstraints.checkEven(...)`:

```kotlin
package com.example.validation

object EvenConstraints {

    @JvmStatic
    fun checkEven(prop: String, value: Int, call: ValidationCall) {
        if (value % 2 != 0) {
            call.propertyError(prop, SingleConstraintError("Even", "Must be even"))
        }
    }
}
```

The descriptor, for example `src/main/resources/constraints/custom-constraints.yaml`:

```yaml
defaults:
  className: com.example.validation.EvenConstraints
constraints:
  - annotation: com.example.validation.Even
```

And the KSP option that points at the directory:

```kotlin
ksp {
    arg("ktor.validation.constraint.dir", "$projectDir/src/main/resources/constraints")
}
```

`@field:Even val count: Int` now generates `EvenConstraints.checkEven("count", it, call)`, called only when the value is present.

The `@Constraint` meta-annotation is optional, but it's what makes the processor recognize the annotation as a constraint. Without it, an annotation whose descriptor is missing or misspelled is ignored without even a warning, and `ktor.validation.strict` can't catch it.

### Recommended: declare the directory as an input

A plain string argument is just a string to Gradle. Editing a descriptor file doesn't rerun KSP, and the generated code stays stale until a clean build. The example application declares the directory as a task input instead:

```kotlin
class ConstraintDirArgumentProvider(
    @get:InputDirectory
    @get:PathSensitive(PathSensitivity.RELATIVE)
    val constraintDir: File
) : CommandLineArgumentProvider {
    override fun asArguments(): Iterable<String> {
        return listOf("ktor.validation.constraint.dir=${constraintDir.absolutePath}")
    }
}

ksp {
    arg(ConstraintDirArgumentProvider(layout.projectDirectory.dir("src/main/resources/constraints").asFile))
}
```

### Descriptor format

```yaml
$schema: constraints-descriptor.schema.yaml  # optional, for IDE completion
defaults:
  className: com.example.EvenConstraints
constraints:
  - annotation: com.example.Even
  - annotation: com.example.Present
    rejectsNull: true
    supportedTypes:
      - kotlin.String
      - kotlin.collections.Collection
  - annotation: com.example.Iban
    className: com.example.BankConstraints
    json:
      className: com.example.JsonBankConstraints
```

| Key | Required | Effect |
|-----|----------|--------|
| `defaults.className` | yes | the class or `object` with the check functions, fully qualified |
| `constraints[].annotation` | yes | the annotation's fully qualified name |
| `constraints[].className` | no | another class than `defaults.className` for this constraint |
| `constraints[].methodName` | no | another function than `check` plus the annotation's simple name |
| `constraints[].json.className`, `json.methodName` | no | where JSON validators call instead; defaults to the typed function |
| `constraints[].rejectsNull` | no | `true` makes the property required; a missing value is reported as `NotNull` |
| `constraints[].supportedTypes` | no | fully qualified Kotlin types the annotation may annotate |

The reference is the [descriptor schema](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.14-alpha/ktor-batterypack-validation-ksp/src/main/resources/constraints-descriptor.schema.yaml), and the [built-in Jakarta descriptor](https://github.com/kamil-perczynski/ktor-batterypack/blob/0.0.14-alpha/ktor-batterypack-validation-ksp/src/main/resources/constraints/jakarta-constraints.yaml) is a complete example.

### How a constraint is called

The generated code calls `className.methodName(prop, value, call, <annotation arguments>)`:

- **Annotation arguments are passed by name**, rendered as Kotlin literals: strings, chars, numbers, enum entries, `KClass` references, arrays (as `arrayOf(...)`) and nested annotations. The check's parameter names must match the annotation's attribute names, or the generated code doesn't compile. `message`, `groups`, `payload` and `flags` are never passed.
- **The class must be callable statically**: an `object`, or a Java class with static methods. A plain class with instance methods produces generated code that doesn't compile.
- **Class names must be fully qualified.** Otherwise generation fails with ``Constraint com.example.Even refers to `EvenConstraints`, which is not a fully qualified class name``.
- **JSON validators pass the value as read from JSON**: an `Int` for an `Int` property, but an `ArrayNode` for a list and an `ObjectNode` for a map or nested object. A constraint that may annotate a list needs an overload for `ArrayNode`, or a separate JSON function through `json.methodName`.
- **`supportedTypes` turns type mistakes into clear build errors.** `kotlin.collections.Collection` matches any collection or array, `kotlin.collections.Map` any map. Without `supportedTypes`, the type isn't checked, and an annotation on the wrong type surfaces as a missing-overload compiler error in generated code.

### Loading order and precedence

The processor loads every `.yaml` and `.yml` file directly in the directory, sorted by name, and ignores other files and subdirectories. Your files are loaded before the built-in Jakarta descriptor, and the first descriptor for an annotation wins. A descriptor for `jakarta.validation.constraints.Email` therefore replaces the built-in `@Email` check.

Constraints are matched by their fully qualified name. A custom `com.example.Email` next to `jakarta.validation.constraints.Email` is a different constraint, and both apply. Give it a `methodName`, such as `checkCorporateEmail`, so the two check functions don't clash.

Unknown keys in a descriptor are ignored without a warning, so a misspelled `rejectNull` has no effect.

### Upgrading from 0.0.13-alpha

The descriptor format changed when generation moved from Handlebars templates to KotlinPoet. `imports`, `jsonImports`, `defaults.simpleClassName`, `callTpl` and `jsonCallTpl` are gone:

| 0.0.13-alpha | 0.0.14-alpha |
|--------------|--------------|
| `imports` + `defaults.simpleClassName: MyConstraints` | `defaults.className: com.example.MyConstraints` |
| `simpleClassName` on a constraint | `className`, fully qualified |
| `callTpl` naming another function | `methodName` |
| `jsonCallTpl` | `json.className` and `json.methodName` |

A file without `defaults.className` fails generation with `Could not deserialize`. A leftover `callTpl` is ignored like any unknown key, so the constraint falls back to `check` plus the annotation's simple name. If no function has that name, the generated code doesn't compile.

## Security notes

- **Lookups in checks reveal data.** A check like `EmailTaken` tells anyone who submits an email whether an account exists for it, and every validation costs a database query. Rate-limit endpoints whose validators look things up, or move the check behind authentication.
- **An empty replace function disables every check of its type.** All fields of that type go unvalidated in that validator, including ones added to the DTO later.
- **Manual dispatch needs an `else` branch.** Without one, a payload with an unknown discriminator passes with no checks at all.
- **Descriptor mistakes fail open.** Misspelled keys are ignored, and a misspelled `annotation` name leaves the constraint unenforced. Meta-annotate custom constraints with `@Constraint` and set `ktor.validation.strict` to `true`, so a constraint without a descriptor fails the build.

## See also

- [Validation Codegen](/validation/validation-codegen): setup, both modes, supported constraints
- [Validation](/validation/validation): the runtime (`ValidationCall`, constraint helpers, JSON readers)
