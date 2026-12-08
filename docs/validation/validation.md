# Validation

`ktor-batterypack-validation` is the runtime half of validation. It provides the result and error types, `ValidationCall`, which collects errors in the shape of the validated object, and the check functions that generated validators call.

It makes three things easy:

- **errors in one predictable shape**: field errors, nested objects and list items come out as a JSON tree that [`DefaultKtorExceptionHandler`](/core/exceptions#the-built-in-mappings) turns into a `400` response,
- **running checks by hand**: the same `Constraints.checkNotBlank` or `Constraints.checkPast` a generated validator calls works in your own code, a custom rule or a test,
- **reading untrusted JSON**: typed readers turn wrong types, malformed dates and out-of-range numbers into field errors instead of exceptions.

Most applications don't call this module directly. [Validation Codegen](/validation/validation-codegen) generates validators from Jakarta annotations, and they call these functions. [JsonBinder](/core/request-binding) runs those validators on request bodies. Use the runtime directly for checks no annotation expresses, for [custom constraints](/validation/validation-codegen-advanced#custom-constraint-descriptors), and to understand what the generated code does.

What it deliberately doesn't do: read annotations at runtime (there's no reflection and no Hibernate Validator), interpolate or translate messages, or support validation groups.

## Dependency

```kotlin
dependencies {
    implementation(batterypackLibs.ktor.batterypack.validation)
}
```

The JSON helpers work on Jackson 3 nodes (`tools.jackson.databind.JsonNode`).

## The simplest working usage

A validator by hand: create a `ValidationCall`, run checks against it, and turn the collected errors into a `ValidationResult`:

```kotlin
import io.github.ktor_batterypack.validation.Constraints
import io.github.ktor_batterypack.validation.ValidationCall
import io.github.ktor_batterypack.validation.ValidationResult

data class Signup(val name: String, val age: Int)

fun validateSignup(signup: Signup): ValidationResult<Signup> {
    val call = ValidationCall()
    Constraints.checkNotBlank("name", signup.name, call)
    Constraints.checkSize("name", signup.name, call, min = 2, max = 100)
    Constraints.checkMin("age", signup.age, call, value = 18)

    val errors = call.finishObject()  // null when no check reported anything
    return if (errors != null) ValidationResult.invalid(signup, errors) else ValidationResult.valid(signup)
}
```

`validateSignup(Signup(name = "", age = 16))` is invalid, with these errors:

```json
{
  "name": [
    { "constraint": "NotBlank" },
    { "constraint": "Size", "message": "Must be longer than min=2" }
  ],
  "age": [
    { "constraint": "Min", "message": "Must be at least 18" }
  ]
}
```

Every check runs, so one field can collect several errors. That's also the exact shape of a generated entry function.

## Using the result

`check()` returns the value when it's valid and throws `ValidationException` when it isn't:

```kotlin
val signup = validateSignup(input).check("Invalid signup")
```

You rarely catch the exception. `DefaultKtorExceptionHandler` maps it to a `400` problem detail with type `VALIDATION_ERROR`, the message as `detail` (`Validation failed` when you pass none) and the error tree under `validation`. See [Exception Handling](/core/exceptions#the-built-in-mappings) for the full response.

When a failure isn't exceptional for your code, use `fold`, or `isValid` and `isInvalid`:

```kotlin
validateSignup(input).fold(
    onValid = { signup -> signupService.register(signup) },
    onInvalid = { _, errors -> log.info("Rejected signup: {}", errors) }
)
```

## Collecting errors with `ValidationCall`

`ValidationCall` is the error collector every check writes into. It has four operations you need for your own checks:

- `propertyError(prop, SingleConstraintError(constraint, message))` reports an error on a property. The property `"$"` means the object itself.
- `nestedProperty(prop)` returns a child call for a nested object. Errors reported on it end up under `prop`.
- `finishObject()` closes a call. On a child, it hands the child's errors to the parent, but only if there are any.
- `listItem()` and `finishList()` do the same for list items.

```kotlin
val addressCall = call.nestedProperty("address")
Constraints.checkPattern("zipCode", signup.address.zipCode, addressCall, regexp = "\\d{2}-\\d{3}")
addressCall.finishObject()
```

```json
{ "address": { "zipCode": [{ "constraint": "Pattern", "message": "Must match \\d{2}-\\d{3}" }] } }
```

**A child call must be finished.** Errors on a child that's never finished are dropped without a trace, and the object passes as valid.

Properties appear in the order their first error was reported. Object-level errors, reported with `"$"`, come last.

A `ValidationCall` also carries the `clock` that temporal checks compare against. Child calls inherit it. See [Temporal checks and the clock](#temporal-checks-and-the-clock).

## The error model

Errors form a tree of `ConstraintError`s. Each type serializes to one JSON shape:

| Type | JSON | Used for |
|------|------|----------|
| `FieldConstraintError` | array of `SingleConstraintError` | the errors of one value |
| `ObjectConstraintError` | object keyed by property name | a nested object or a map |
| `ListConstraintError` | `{ "errors": [...], "items": [...] }` | a list: errors on the list itself, then one entry per item, `null` for valid items |

`SingleConstraintError(constraint, message)` is one violation. `constraint` names the rule, usually the annotation's simple name. `message` is optional and left out of the JSON when it's `null`. The full error shape of generated validators is on [Validation Codegen](/validation/validation-codegen#error-output-shape).

## Constraint helpers

`Constraints` holds one check per Jakarta constraint. Each check is named `check` plus the annotation's simple name and takes the property name, the value, the call, and the annotation's arguments:

| Check | Values | Arguments |
|-------|--------|-----------|
| `checkNotNull`, `checkNull` | anything | |
| `checkNotEmpty` | `String`, `Collection`, `Array`, `Map` | |
| `checkNotBlank` | `String` | |
| `checkSize` | `String`, `Collection`, `Array`, `Map` | `min`, `max` |
| `checkMin`, `checkMax` | `Byte`, `Short`, `Int`, `Long`, `Float`, `Double`, `BigInteger`, `BigDecimal` | `value: Long` |
| `checkPositive`, `checkPositiveOrZero`, `checkNegative`, `checkNegativeOrZero` | the same numbers | |
| `checkDecimalMin`, `checkDecimalMax` | the same numbers and `String` | `value: String`, `inclusive = true` |
| `checkDigits` | the same numbers and `String` | `integer`, `fraction` |
| `checkPast`, `checkPastOrPresent`, `checkFuture`, `checkFutureOrPresent` | `java.time` temporals, `MonthDay`, `Date`, `Calendar` | |
| `checkPattern` | `String` | `regexp` |
| `checkEmail` | `String` | `regexp` |
| `checkAssertTrue`, `checkAssertFalse` | `Boolean` | |

**Pass the arguments by name.** `checkSize` takes `min, max` for a `String` but `max, min` for collections, arrays and maps. Positional arguments compile for both and silently swap the bounds for one of them. Generated validators always pass them by name.

`checkPattern` requires the whole string to match, like Jakarta's `@Pattern`. Compiled patterns are cached per pattern string.

`checkEmail` ignores its `regexp` argument. It always checks against `^[^\s@]+@[^\s@]+\.[^\s@]+$`: something without spaces, one `@`, and a dot in the domain. `@Email(regexp = ".*@example\\.com")` therefore doesn't restrict the domain. Add a `@Pattern` for that.

### Temporal checks and the clock

`checkPast`, `checkPastOrPresent`, `checkFuture` and `checkFutureOrPresent` compare against the call's `clock`, `Clock.systemDefaultZone()` by default. Points in time (`Instant`, `OffsetDateTime`, `ZonedDateTime`, `Date`, `Calendar`) are compared as instants. Local types (`LocalDate`, `LocalDateTime`, `LocalTime`, `YearMonth`, `Year`, `MonthDay`, and the `java.time.chrono` dates) are compared with the current date or time in the clock's zone.

That zone matters for local types. A server running in UTC considers it still yesterday at 00:30 in Warsaw, so a `LocalDate` of today's Warsaw date is in the future for another hour or two. Pass a clock in the zone your dates are meant in:

```kotlin
val call = ValidationCall(clock = Clock.system(ZoneId.of("Europe/Warsaw")))
```

A fixed clock makes temporal checks testable:

```kotlin
val call = ValidationCall(clock = Clock.fixed(Instant.parse("2026-01-01T00:00:00Z"), ZoneOffset.UTC))
Constraints.checkPast("birthDate", LocalDate.parse("2026-01-01"), call)  // today isn't in the past
```

Generated validators take the clock as a constructor argument (see [Advanced Validation Codegen](/validation/validation-codegen-advanced#the-clock)).

## JSON validation

JSON validators check a payload before it's deserialized, so they read values from Jackson nodes instead of typed properties. Three objects provide the readers and checks for that, and they're also what you use in [manual JSON checks](/validation/validation-codegen-advanced#manual-checks-add-and-replace).

### `JsonTypeChecks`

Each reader takes a property name and an object node, and returns the typed value or `null`:

```kotlin
val from = JsonTypeChecks.checkLocalDate("from", node, call)
val to = JsonTypeChecks.checkLocalDate("to", node, call)

if (from != null && to != null && from.isAfter(to)) {
    call.propertyError("from", SingleConstraintError("DateRange", "Must not be after to"))
}
```

- **A missing property or JSON `null` returns `null` without an error.** Use `checkNotNull` to require a value.
- **A wrong JSON type is reported as `Type`**: `Expected string but was number`.
- **A malformed value is reported as `Format`** (`Must be a valid local date`), **a number that doesn't fit as `Range`** (`Value is out of range for integer`).
- **The call is optional.** Without one, the reader reports nothing and only returns the value or `null`, which is handy when a generated check already reports the problem.
- **The property `"$"` reads the node itself**, which is how list items are checked.

| Reader | Accepts |
|--------|---------|
| `checkString` | a JSON string |
| `checkInt`, `checkLong` | an integral number, or a string of digits such as `"42"`; `1.5` is a `Type` error, `3000000000` for an `Int` a `Range` error |
| `checkFloat`, `checkDouble`, `checkBigDecimal` | a number or a numeric string; `NaN` and infinity are rejected |
| `checkBoolean` | `true` or `false` |
| `checkUuid`, `checkLocalDate`, `checkLocalDateTime`, `checkLocalTime`, `checkOffsetDateTime`, `checkInstant` | an ISO-8601 string that also parses, so `2024-02-30` is rejected |
| `checkObject`, `checkArray` | an object or an array node |
| `checkNotNull` | anything but a missing property or `null`; reports `NotNull` otherwise |
| `checkEnum`, `checkTypeId` | a string from a given set; reports `EnumValues` with the allowed values |

Numbers are accepted as numeric strings, so `"age": "42"` passes. Malformed input never throws: parse failures and overflows become errors. A request with `"day": "2024-13-45"` or `"count": 1e400` gets a `400` with field errors, not a `500`.

### `JsonConstraints` and `StringFormats`

`JsonConstraints` holds the JSON versions of `checkSize` and `checkNotEmpty` for `ArrayNode` and `ObjectNode`. JSON validators use them for list and map properties, where there's no Kotlin collection to check yet. For strings, they delegate to `Constraints`.

`StringFormats` checks only the *shape* of a string (`checkUuid`, `checkLocalDate`, `checkLocalTime`, `checkLocalDateTime`, `checkOffsetDateTime`, `checkInstant`) and returns `true` or `false`. It doesn't parse, so `StringFormats.checkLocalDate("day", "2024-02-30")` returns `true`. Use the `JsonTypeChecks` reader unless the shape is all you need.

## Security notes

- **Patterns run on client input.** `checkPattern` uses `java.util.regex`, which backtracks. A pattern with nested quantifiers, such as `(a+)+$`, can spend seconds on one crafted string. Every constraint on a property runs, so a `@Size(max = 100)` next to the `@Pattern` doesn't stop the regex from seeing a longer string. Keep patterns simple, and limit the request body size in Ktor.
- **Never pass a client-supplied pattern to `checkPattern`.** Besides the backtracking risk, every distinct pattern string stays in the pattern cache for the lifetime of the JVM.
- **`checkEmail` isn't a sanitizer.** It accepts quotes, angle brackets and most other characters. Escape email addresses like any other user input before putting them into HTML, SQL or a mail header.
- **Error messages echo constraint arguments, not input.** Responses contain bounds, patterns and allowed enum values, never the submitted value. Don't encode anything confidential in a pattern or an enum.

## See also

- [Validation Codegen](/validation/validation-codegen): generating validators from Jakarta annotations
- [Request Binding](/core/request-binding): running validators on request bodies and query parameters
- [Exception Handling](/core/exceptions): how `ValidationException` becomes a `400`
