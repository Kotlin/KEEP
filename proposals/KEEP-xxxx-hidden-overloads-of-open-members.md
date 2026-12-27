# Hidden Overloads of Open Members

* **Type**: Design Proposal
* **Author**: Mikhail Vorobev
* **Contributors**: Marat Akhin, Alejandro Serrano
* **Status**: Draft
* **Discussion**: TBD
* **Prototype**: [PR](https://github.com/InversionSpaces/kotlin/pull/2)
* **Related Proposals**: [Signature Discriminator](https://github.com/Kotlin/KEEP/pull/503)

# Abstract

Libraries sometimes need to change the signature of a declaration
while remaining binary compatible with previously compiled consumers.
If the new signature is a valid overload of the old one,
they both can be kept in the source code to preserve binary compatibility,
while the old declaration is hidden from the public API at the source level.
However, some changes, like change of the return type or suspendness,
do not result in a valid overload according to the Kotlin language.
Currently, annotating the old declaration with `@Deprecated(level = HIDDEN)`
solves the issue, but only for effectively final declarations, and, in case of return type change, only on the JVM.

This document proposes to extend the same mechanism to open members and `expect`/`actual` declarations.
Hidden deprecated members no longer conflict with their overloads, including open and abstract ones.
Within such a set of overloads, the compiler distinguishes declarations
by their return type and suspendness, in particular, for override matching.
For example:

```kotlin
open class Base {
    @Deprecated("Kept for binary compatibility", level = DeprecationLevel.HIDDEN)
    open fun foo(): Int = 1
    open fun foo(): Long = 2
}

class Derived : Base() {
    override fun foo(): Long = 3 // overrides only foo(): Long
}
```

To support return type changes on KLIB-based platforms,
we also propose to include the return type in KLIB declaration signatures.

# Table of Contents

<!-- TOC -->
* [Abstract](#abstract)
* [Motivation](#motivation)
* [Current Approaches](#current-approaches)
  * [Discriminator Parameter](#discriminator-parameter)
  * [Hidden Deprecated Declaration](#hidden-deprecated-declaration)
  * [Renaming with `@JvmName`](#renaming-with-jvmname)
* [Goal](#goal)
* [Proposal](#proposal)
  * [Conflicting Overloads](#conflicting-overloads)
  * [Override Matching](#override-matching)
  * [`expect`/`actual` Matching](#expectactual-matching)
  * [Binary Signature](#binary-signature)
  * [Properties](#properties)
* [Limitations and Open Questions](#limitations-and-open-questions)
  * [Resolving to the Old Declaration](#resolving-to-the-old-declaration)
  * [Type Erasure](#type-erasure)
  * [Covariant Overrides](#covariant-overrides)
  * [External Implementers](#external-implementers)
  * [Java Implementers](#java-implementers)
  * [Implicit Return Types](#implicit-return-types)
* [Alternatives](#alternatives)
  * [Dedicated Annotations](#dedicated-annotations)
  * [Signature Discriminator](#signature-discriminator)
<!-- TOC -->

# Motivation

Consider `kotlinx.datetime` moving `Instant` to `kotlin.time`:

```kotlin
// Before
public fun LocalDateTime.toInstant(timeZone: TimeZone): kotlinx.datetime.Instant

// After
public fun LocalDateTime.toInstant(timeZone: TimeZone): kotlin.time.Instant
```

To preserve binary compatibility with already compiled users,
the library would like to keep both declarations in binary and make recompiled users use the new one.
For effectively final declarations, Kotlin partially supports this with `@Deprecated(level = HIDDEN)`:

```kotlin
public fun LocalDateTime.toInstant(timeZone: TimeZone): kotlin.time.Instant

@Deprecated("Use kotlin.time.Instant", level = DeprecationLevel.HIDDEN)
public fun LocalDateTime.toInstant(timeZone: TimeZone): kotlinx.datetime.Instant
```

If both declarations are effectively final,
annotating one of them with `@Deprecated(level = HIDDEN)` disables
Kotlin frontend-level checks for conflicting overloads.
On the JVM, return type is a part of the method descriptor, so the code compiles and runs as expected.
KLIB-based backends, however, report a signature clash error,
because return type is currently not a part of KLIB declaration signature.
This is why `kotlinx.datetime`, a multiplatform library, could not use this pattern
and [resorted](https://github.com/Kotlin/kotlinx-datetime/blob/c2175995417a2a9d291a3de5d7b65fb5c1c408b2/core/common/src/TimeZone.kt#L400)
to a redundant `OverloadMarker` parameter to make signatures of the overloads different.

The same pattern is not applicable for open members, even on the JVM,
because conflicting overloads are still reported by the Kotlin frontend.
Disregarding the conflicting overloads error, it is impossible to override such members anyway,
because a single override in an inheritor matches both members,
so its return type must be compatible with both, which is impossible here:

```kotlin
interface Clock {
    @Deprecated("Use kotlin.time.Instant", level = DeprecationLevel.HIDDEN)
    fun now(): kotlinx.datetime.Instant = now().toDeprecatedInstant()
    fun now(): kotlin.time.Instant // error: conflicting overloads
}

class SystemClock : Clock {
    // error: return type mismatch on override: 
    // kotlin.time.Instant is not a subtype of kotlinx.datetime.Instant
    override fun now(): kotlin.time.Instant = kotlin.time.Clock.System.now()
}
```

The same problem arises when an open member changes suspendness:

```kotlin
interface Repository {
    @Deprecated("Use the suspending variant", level = DeprecationLevel.HIDDEN)
    fun load(id: Long): Item
    suspend fun load(id: Long): Item // error: conflicting overloads
}
```

# Current Approaches

Below are the approaches libraries currently use to work around the problem.

## Discriminator Parameter

The new declaration gets an additional parameter with a default value, so its signature differs from the old one:

```kotlin
public fun LocalDateTime.toInstant(
    timeZone: TimeZone,
    youShallNotPass: OverloadMarker = OverloadMarker.INSTANCE
): kotlin.time.Instant

@PublishedApi
@kotlin.internal.LowPriorityInOverloadResolution
internal fun LocalDateTime.toInstant(timeZone: TimeZone): kotlinx.datetime.Instant
```

Outside the library, only the new declaration is visible, as the old one is `internal`.
At the same time, `@PublishedApi` makes the old declaration a part of the library binary API,
so already compiled users can still link against it.

Inside the library, however, a call `toInstant(timeZone)` would resolve to the old declaration,
because Kotlin prefers candidates that do not use default arguments.
This is why `@kotlin.internal.LowPriorityInOverloadResolution` is necessary
to give the new declaration priority.

It works on all platforms and for open members, and the old declaration can stay resolvable, e.g. for internal use.
However, the marker parameter clutters the public API: it is visible to callers, to implementers, and in platform export.
Also, `@kotlin.internal.LowPriorityInOverloadResolution` is internal to the Kotlin standard library,
so third-party libraries can use it only by suppressing the corresponding error, which is not supported.

## Hidden Deprecated Declaration

The old declaration is annotated with `@Deprecated(level = HIDDEN)`:

```kotlin
public fun Route.webSocketRaw(/*...*/): Route

@Deprecated("Use the variant that returns Route.", level = DeprecationLevel.HIDDEN)
public fun Route.webSocketRaw(/*...*/)
```

It clearly expresses the intent and does not affect the new declaration.
However, as described in [Motivation](#motivation), 
it works only for effectively final declarations, and, in case of return type change, only on the JVM.
Also, the old declaration becomes unresolvable.

## Renaming with `@JvmName`

The old declaration is renamed in the source code, while `@JvmName` keeps its original name on the JVM:

```kotlin
fun fileSize(path: String): Long = TODO()

@PublishedApi
@JvmName("fileSize")
internal fun fileSizeInt(path: String): Int = TODO()
```

The old declaration stays resolvable under the new name.
However, this preserves binary compatibility only on the JVM.
On KLIB-based platforms, the return type is not a part of the binary signature,
so already compiled users still link against the new declaration.
Some return type changes are thus binary compatible there,
e.g. from `Unit` to some type, or from `A` to its subtype `B`.
Others, like `Int` to `Long` above, might fail at runtime.
It also works only for final declarations, as `@JvmName` is not supported on open members.

# Goal

The goal of the following proposal is to provide better support for
binary compatible library API evolution in Kotlin expressed as overloads in the source code.
In particular, expand already existing semantics of hidden overloads 
for open members and `expect`/`actual` declarations.

Secondary goal is to keep this mechanism independent of the platform export.
Preferably, it should not affect the platform symbol of a declaration on the JVM, i.e. it should not require mangling,
and on other platforms it should only extend the existing mangling scheme.

Note that the aim is to support only semantic changes in declarations.
As mentioned in [Motivation](#motivation), suspendness and the return type change
are the most important cases which Kotlin does not support at the moment.
For example, supporting the following cases is a *non-goal*:
* Keeping two declarations with exactly the same signature.
* Keeping two overloads that differ in parameter names.

# Proposal

We introduce a notion of **hidden overload set**, 
it is a set of overloads of a Kotlin declaration that are:
* conflicting according to the current Kotlin rules,
* declared in a single scope,
* all except at most one annotated with `Deprecated(level=HIDDEN)`.

For example:

```kotlin
interface I {
    @Deprecated("...", level=HIDDEN)
    fun foo(): Int // (1)
}

class A : I {
    fun foo(a: Int): Int = TODO() // (2)
    
    @Deprecated("...", level=HIDDEN)
    fun foo(): Long = TODO() // (3)
    @Deprecated("...", level=HIDDEN)
    suspend fun foo(): Long = TODO() // (4)
    fun foo(): Unit = TODO() // (5)
}
```

Here, declarations `(3)`, `(4)` and `(5)` form a hidden overload set.
Declaration `(1)` is excluded because it is declared in a different scope,
while `(2)` is excluded because it does not conflict with other ones
according to the current Kotlin rules.

We propose to include suspendness and the return type of declarations 
forming a hidden overload set in the following declaration signatures Kotlin compiler uses:
* conflicting overloads check signature: 
  overloads should not be reported as conflicting if their suspendness or return type differ.
* override matching signature:
  overrides should be matched by suspendness and **exact** return type.
* `expect`/`actual` matching signature:
  similarly to overrides, `expect`/`actual` pairs should be matched by suspendness and **exact** return type.
* binary signature:
  if suspendness or return type of declarations differ, their platform signatures are guaranteed to not clash,
  except for JVM type erasure (see [Type Erasure](#type-erasure)).

In the sections below, each point is examined in more detail.

## Conflicting Overloads

Currently, hidden overload set declarations are never reported 
as conflicting overloads if they are effectively final.
However, if there is nothing to differentiate them on a platform,
a platform declaration clash is reported:

```kotlin
@Deprecated("...", level = DeprecationLevel.HIDDEN)
fun foo(): Int = 42 // error: platform declaration clash
fun foo(): Int = 24 // error: platform declaration clash
```

For hidden overload sets composed of open members,
we propose to still perform conflicting overloads check,
but relax it to include suspendness and return type
as valid overload differentiators:

```kotlin
interface I {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun foo(): Long
    fun foo(): Unit // return type differ, so a valid overload
}
```

Conflicting overloads should still be reported:

```kotlin
interface I {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun foo(a: Int): Long // error: conflicting overloads
    fun foo(b: Int): Long // error: conflicting overloads
}
```

## Override Matching

To make binary compatible API evolution possible for open members,
overriding old and new declarations separately should be possible.
For this, we propose to make override matching stricter 
for declarations forming a hidden overload set:
it should take suspendness and **exact** return type into account.
For example:

```kotlin
interface I {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun foo(): Long // (1)
    fun foo(): Int  // (2)
}

class Impl : I { 
    @Deprecated("...", level = DeprecationLevel.HIDDEN) 
    override fun foo(): Long = TODO() // overrides (1)
    override fun foo(): Int = TODO()  // overrides (2)
}
```

We propose to match by **exact** return type and thus 
prohibit covariant overrides for hidden overload sets,
because otherwise overrides could get ambiguous:

```kotlin
interface Repository<Item> {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun items(): Collection<Item>
    fun items(): List<Item>
}

class InMemoryRepository<Item> : Repository<Item> {
    override fun items(): ArrayList<Item> = TODO() // overrides the old, the new, or both?
}
```

Note that a hidden overload set does not have to be declared in a parent,
it can appear in a child and enable the same stricter override matching logic:

```kotlin
interface Chainable {
    fun append(): Chainable // (1)
}

class Builder : Chainable {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun append(): Unit = TODO()
    override fun append(): Chainable = TODO() // overrides (1)
}
```

The constraint of being declared in a single scope for a hidden overload set is important.
For example, no hidden overload set is present below, so override matching works as usual:

```kotlin
interface Taggable {
    @Deprecated("Tags are no longer supported", level = DeprecationLevel.HIDDEN)
    fun tags(): Collection<String> // (1)
}

interface Labeled {
    fun tags(): List<String> // (2)
}

class Article : Taggable, Labeled {
    override fun tags(): List<String> = TODO() // overrides both (1) and (2)
}
```

## `expect`/`actual` Matching

Covariant actualization is prohibited in Kotlin at the moment.
Otherwise, we propose rules for `expect`/`actual` matching similar
to those for override matching:

```kotlin
// common
@Deprecated("...", level = DeprecationLevel.HIDDEN)
expect fun fileSize(path: String): Int  // (1)
expect fun fileSize(path: String): Long // (2)

// JVM
@Deprecated("...", level = DeprecationLevel.HIDDEN)
actual fun fileSize(path: String): Int = TODO()  // actualizes (1)
actual fun fileSize(path: String): Long = TODO() // actualizes (2)
```

## Binary Signature

Changes proposed above are mostly concerned with the Kotlin frontend.
Declaration in a hidden overload set can be still indistinguishable on the platform,
so a platform signature clash would occur and the code would be rejected by a backend.

This does not seem to be the issue for suspend overloads, 
as suspend functions are transformed to have additional parameter
compared to a non-suspend versions.
And parameter overloads are supported by all backends.

Return type overloads, however, work only on JVM, because JVM method descriptor includes the return type.
Even for effectively final declarations inside a hidden overload set
a platform signature clash is reported on KLIB-based backends at the moment,
because return type is not a part of binary signature in KLIB.

We propose to include the declaration return type into KLIB binary signature.
Unlike on the JVM, it could be stored in full, without erasure.
This could require symbol name mangling in actual platform code,
but this is already the case for other kinds of overloads supported in Kotlin
but not allowed on the platform.

## Properties

We propose to also extend the rules above to properties.
Properties with the same name declared in the same scope are reported as redeclarations,
but for the purpose of this proposal they are regarded as conflicting overloads.
For example:

```kotlin
interface Config {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    val timeout: Long get() = timeout.inWholeMilliseconds

    val timeout: Duration
}

class DefaultConfig : Config {
    override val timeout: Duration = 30.seconds // overrides only timeout: Duration
}
```

# Limitations and Open Questions

## Resolving to the Old Declaration

Marking an old declaration with `Deprecated(level=HIDDEN)` makes it inaccessible through normal means.
However, a library might still want to be able to call it internally, e.g. to exercise it in tests.
There are workarounds: extract implementation into a visible helper, or use reflection.

A possible extension is to also allow `DeprecationLevel.WARNING` and `DeprecationLevel.ERROR` overloads in hidden overload sets:
* Overloads annotated with `Deprecated(level=WARNING)` (or `ERROR`) are included in a hidden overload set.
* For call-site resolution, those overloads are of low priority,
  as if they are annotated with internal `@LowPriorityInOverloadResolution`.

This way, new users would resolve to the new declaration,
but the old one would still be accessible, though with some inconvenience and error suppression:

```kotlin
@Deprecated("Use Long", level = DeprecationLevel.WARNING)
fun size(): Int = size().toInt()
fun size(): Long = TODO()

val new = size() // resolves to size(): Long
@Suppress("DEPRECATION")
val old: () -> Int = ::size // reaches size(): Int
```

## Type Erasure

As mentioned above, return type is included in the method descriptor on the JVM,
however, declarations are still indistinguishable if their erased return types are the same.
For example:

```kotlin
@Deprecated("...", level = DeprecationLevel.HIDDEN)
fun ids(): List<String> = ids().map { it.toString() } // error: platform signature clash
fun ids(): List<Long> = TODO() // error: platform signature clash
```

For effectively final declarations, this can be mitigated by renaming the new declaration on the JVM:

```kotlin
@Deprecated("...", level = DeprecationLevel.HIDDEN)
fun ids(): List<String> = ids().map { it.toString() }
@JvmName("idsLong")
fun ids(): List<Long> = TODO()
```

However, for open members, this proposal does not provide a solution for such cases.

## Covariant Overrides

Requiring exact return type match on override when a hidden overload set is involved 
might be too restrictive and inconvenient.
Take the `Builder` example:

```kotlin
interface Chainable {
    fun append(): Chainable
}

class Builder : Chainable {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun append(): Unit = TODO() // old signature
    
    // can't return `Builder`: it would not match `Chainable.append` exactly
    override fun append(): Chainable = TODO()
}
```

The code that uses `Builder` would get back `Chainable` instead of more precise `Builder`.
A possible solution is to allow a covariant override
when the hidden overload set is contained in the inheritor rather than the parent,
and exactly one member of the set is compatible with the overridden declaration.

## External Implementers

The main goal of this proposal is to allow preserving binary compatibility for callers.
External implementers compiled against the old version of a library might however fail at runtime
if the new declaration is abstract, because they override only the old one:

```kotlin
// library v2
interface Clock {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun now(): kotlinx.datetime.Instant = now().toDeprecatedInstant() // (1)
    fun now(): kotlin.time.Instant // (2)
}

// external implementation compiled against library v1
class SystemClock : Clock {
    override fun now(): kotlinx.datetime.Instant = TODO() // overrides (1)
}

// library v2
fun elapsed(clock: Clock) = clock.now() // fails at runtime for `SystemClock`
```

To support such implementers, the new declaration has to provide a default implementation in terms of the old one.
This is impossible with the current proposal because the old declaration is unresolvable
(see [Resolving to the Old Declaration](#resolving-to-the-old-declaration) for a possible extension addressing this):

```kotlin
interface Clock {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun now(): kotlinx.datetime.Instant
    // `now()` resolves to the new declaration, so `toStdlibInstant()` is unresolved
    fun now(): kotlin.time.Instant = now().toStdlibInstant() 
}
```

## Java Implementers

Java does not allow declaring methods that differ only in return type,
so a Java class cannot override all members of a hidden overload set:

```kotlin
interface Clock {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun now(): kotlinx.datetime.Instant
    fun now(): kotlin.time.Instant
}
```

```java
class SystemClock implements Clock {
    @Override public kotlinx.datetime.Instant now() { ... } // error: duplicate method
    @Override public kotlin.time.Instant now() { ... }      // error: duplicate method
}
```

Thus, Java can implement such an interface only if all but one member
of a hidden overload set have default implementations.

## Implicit Return Types

Matching an override by exact return type requires knowing its return type before its body is analyzed.
So an explicit return type is required for overrides that may match a member of a hidden overload set:

```kotlin
open class Base {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    open fun foo(): Int = 1
    open fun foo(): Long = 2
}

class Derived : Base() {
    override fun foo() = 3L // error: return type of this override must be explicitly specified
}
```

# Alternatives

## Dedicated Annotations

We considered dedicated annotations, `@ReturnTypeOverload` and `@SuspendnessOverload`,
that make the return type or suspendness of a declaration significant
for conflicting overloads check, override matching and `expect`/`actual` matching:

```kotlin
interface I {
    fun method(): Int

    @ReturnTypeOverload
    fun method(): Long
}
```

We decided against them because:
* In practice, the old declaration is usually deprecated, so `@Deprecated(level = HIDDEN)`
  already expresses the intent, and new annotations would be redundant.
* `@Deprecated(level = HIDDEN)` already supports binary compatible API changes for final members,
  so extending it to open members is reasonable.
* New annotations would require a separate mechanism to control resolvability of the overloads.

## Signature Discriminator

Proposed [`@SignatureDiscriminator`](https://github.com/Kotlin/KEEP/pull/503) allows adding 
a separate string-valued component to the declaration signature used in
conflicting overloads check, override matching, `expect`/`actual` matching and binary signature generation.
This enables users to distinguish otherwise conflicting or clashing declarations.

Compared to it, the current proposal is better scoped:
* It does not interfere with platform export.
  On the JVM, it does not require mangling, as the return type is already a part of the method descriptor.
  On other platforms, symbol names are already derived from the Kotlin signature,
  so including the return type there only extends the existing approach.
* It distinguishes declarations only by return type and suspendness,
  and thus does not allow distinguishing arbitrary declarations, e.g. ones that differ only in parameter names.
  We consider this an advantage, as it limits the feature to its intended use cases.

On the other hand, the current proposal does not resolve JVM platform clashes caused by type erasure
(see [Type Erasure](#type-erasure)).

`@SignatureDiscriminator` also requires the whole inheritance chain to be marked with the annotation,
while the current proposal allows migrating an implementation independently of an interface,
as in the `Builder` use-case:

```kotlin
interface Chainable {
    fun append(): Chainable // (1)
}

class Builder : Chainable {
    @Deprecated("...", level = DeprecationLevel.HIDDEN)
    fun append(): Unit = TODO() // old signature
    override fun append(): Chainable = TODO() // overrides (1)
}
```
