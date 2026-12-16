# Extensible enum and sealed classes

* **Type**: Design proposal
* **Authors**: Alejandro Serrano Mena
* **Contributors**: Marat Akhin, Joffrey Bion, Nikolai Kasyanov, Wojciech Litewka, Michail Zarečenskij, Filipp Zhinkin
* **Discussion**: [KEEP-513](https://github.com/Kotlin/KEEP/discussions/513)
* **Related YouTrack issue**: [KT-38750](https://youtrack.jetbrains.com/issue/KT-38750)
* **Status**: Public discussion

## Abstract

We propose a way to mark enum and sealed classes as "extensible". Such an
annotation changes how exhaustiveness is computed when matching over them,
but brings no other changes in behavior. In `when` expressions over extensible
classes it is possible to mark the last branch as `else unknown` to ensure 
exhaustiveness of the rest of the branches.

## Table of contents

* [Abstract](#abstract)
* [Table of contents](#table-of-contents)
* [Motivation](#motivation)
* [Design choices](#design-choices)
* [Proposal](#proposal)
  * [So `@Extensible` and `else unknown` everywhere?](#so-extensible-and-else-unknown-everywhere)
* [Technical details](#technical-details)
* [Comparison to other languages](#comparison-to-other-languages)

## Motivation

Forward compatibility is an important characteristic of code. In short, this
refers to code being resilient to changes in upstream libraries, whenever the
downstream code can already handle those cases. For example, Kotlin code is
in general forward compatible to adding new superclasses to an existing class.
New features such as [name-based destructuring](./KEEP-0438-name-based-destructuring.md)
move the language in that direction — code is now forward compatible to the
reordering of properties and their conversion from primary to non-primary
property, and vice versa.

Alas, it is currently difficult to write code which is forward compatible when
using sealed or enum classes, without sacrificing some safety. The tension is
between the _present_ and _future_ exhaustiveness: `sealed` or `enum` in a class
both promises that the current inheritors or entries are the only ones, 
_and that they will remain like that_. The missing piece is being able to state
that a class may be **extended** in the future.

To make matters more concrete, consider the following enumeration,

```kotlin
enum class Version {
    VERSION_0_9,
    VERSION_1_0
}
```

The compiler ensures that you cover all cases when dealing with this class
in a `when` expression:

- If an entry is missing, the compiler reports an error stating that 
  _'when' expression must be exhaustive_,
- If we have all entries, having an `else` branch results in a warning stating
  _'when' is exhaustive so 'else' is redundant here_.

On the other hand, we _expect_ `Version` to grow in the future. Even more so,
we want users of the library to be ready when such extension occurs. Right now,
the only way to have diagnostic-free code is to match on every entry and have
no `else`, which means the code needs to be **recompiled** whenever an entry is
added.

For example, [`androidx.compose.ui.input.key.Key`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/ui/ui/src/commonMain/kotlin/androidx/compose/ui/input/key/Key.kt)
in Compose is currently defined as a inline value class and hard-coded instances.
This is a perfect example of a class which ought to be an enumeration, but cannot
be because it may grow in future versions.

**Workaround.** For sealed classes you may work around this problem
by introducing a private or internal inheritor.

```kotlin
sealed interface Version {
    data object VERSION_0_9 : Version
    data object VERSION_1_0 : Version
    private data object Else : Version
}
```

This forces an `else` branch where such inheritor is not visible.
However, by doing so you loose the exhaustiveness check altogether, whereas
sometimes it's useful for the compiler to detect that a new inheritor has been
added (while keeping binary compatibility).

## Design choices

**Source compatibility.** The behavior of existing code, and whether it is
accepted by the compiler, should not be change. The only exception should be
marking an _existing_ enum or sealed class as extensible, which would
require any exhaustive `when` without `else` to add a new branch.

> [!NOTE]
> Oh the irony: making a class more _forward compatible_ is not _backward compatible_.

In particular, we do not want to change the semantics of the existing `else`.
Such a branch should cover _all_ cases not covered by previous branches, and
having an `else` branch (without guard) is enough to make a `when` expression
exhaustive.

**Code generation.** The way the compiler generates code should not change.
In particular, any new form of `else` branch should still compile as a 
"regular" `else` branch.

**Exhaustive in the inside.** Code that is compiled "at the same time" 
as the sealed or enum class 
(in the sense of the [_shared internals_ proposal](./KEEP-0451-shared-internals.md))
should keep the same rules for exhaustiveness as if it was not marked as
extensible. This way the code keeps its alignment.

**Annotation.** Whether an enum or sealed class is extensible should
be marked as an annotation (as opposed to a modifier). Whether the class is
extensible doesn't really impact the behavior of the code, only the
diagnostics produced for exhaustiveness.

> [!NOTE]
> The Kotlin Language Evolution team run a 
> [public survey](https://forms.gle/X3Fw6y1cBtMpQoXS6),
> where it was clear that a modifier or annotation was preferred over a
> symbol (like `else?`).

## Proposal

We propose a new annotation to signal that a enum or sealed class should
be treated as extensible.

```kotlin
@Extensible enum class Version {
    VERSION_0_9,
    VERSION_1_0
}
```

With this annotation the compiler requires an `else` branch.

```kotlin
when (version) {
    VERSION_0_9 -> ...
    VERSION_1_0 -> ...
    else -> ...  // without it, 'when' expression must be exhaustive
}
```

But we also introduce a version of `else` that matches only "future" entries.
That way we may keep exhaustiveness checking for the known entries.
For example, the following code raises a non-exhaustiveness error about a
missing `VERSION_1_0` branch.

```kotlin
when (version) {
    VERSION_0_9 -> ...
    else unknown -> ...
}
```

There's an important difference regarding compatibility:

- `else` promises _both_ binary and source compatibility when new inheritors
  or entries are added to the class,
- `else unknown` promises binary compatibility but _not_ source compatibility.

### So `@Extensible` and `else unknown` everywhere?

**Not at all.** When investigating real-world use cases for extensible
enum and sealed classes, we see that the most usual scenario for their usage is
when the downstream user only needs to handle a few cases:

- In the case of `androidx.compose.ui.input.key.Key`, your application usually
  responds to some of the keys, but not all of them.
- In the case of `Version`, you often need to handle some quirk or incompatibility
  in some (usually older) version.

In both cases, the downstream user is well-served with `else`, as done right now.
The upstream library author is the main one benefitting from `@Extensible`,
since exhaustiveness is now required inside the module (so safer code) without 
imposing such restriction elsewhere.

**`unknown` is for followers.** However, there are some situation in which
exhaustiveness is actually important. Imagine a hierarchy describing all kinds
of declarations and expressions in Kotlin (its Abstract Syntax Tree).

1. Most compiler plugins only need to match on some particular declaration or
   expression, so `else` works perfectly for that case.
2. A few tools, like a formatter, need to ensure that they handle _all_ possible
   declarations and expressions. Those would use `else unknown` instead.

In other words, `else unknown` is geared towards code that needs to _follow_
the evolution of another library very closely.

## Technical details

**The `@Extensible` annotation.** We introduce the following annotation
in the standard library.

```kotlin
@Target(AnnotationTarget.CLASS)
annotation class Extensible
```

The compiler should check that the annotation is used only in enum or sealed
classes.

> [!NOTE]
> The naming of the annotation itself it still open to debate.
> Other potential names include `@Evolvable`, and `@Melted` and `@Thawed`
> (as opposed to `@frozen` used in Swift).

**Exhaustiveness.** For exhaustiveness purposes, a class marked with the
`@Extensible` annotation should be considered in the same way as an
_open_ class outside the module that defines the class and any module with
a [stability sharing](./KEEP-0451-shared-internals.md#sharing-levels)
relationship to it.

**New forms of `else`.** We extend the grammar for [`else` branches](https://kotlinlang.org/spec/syntax-and-grammar.html#grammar-rule-whenEntry)
with an additional

```diff
     whenEntry : whenCondition [{NL} whenEntryAddition] {NL} '->' {NL} controlStructureBody [semi]
-              | 'else' [ whenEntryGuard ] {NL} '->' {NL} controlStructureBody [semi]
+              | 'else' [ elseSuffix ] {NL} '->' {NL} controlStructureBody [semi]

+   elseSuffix : whenEntryGuard | elseModifier

+ elseModifier : 'unknown'
```

**Single final `else`.** Following the [current specification](https://kotlinlang.org/spec/expressions.html#when-expressions)
there must be **at most one** `else` branch without a guard, and it must be
the **last** one. In particular, that means that you can**not** have an
`else unknown` branch and an `else` branch in the same `when` expression.

**Non-exhaustive types.** For the purposes of this document, we define a notion
of _non-exhaustive type_:

- Enum and sealed classes are non-exhaustive if any of these holds:
  - marked with the `@Extensible` annotation,
  - defined as `expect` classes,
  - there's an inheritor or entry not visible at the use site (for whatever reason),
  - (only for sealed classes) there's a non-exhaustive inheritor,
- Other kinds of final classes are not non-exhaustive,
- Any other classifier is non-exhaustive,
- A nullable type `T?` propagates the non-exhaustiveness of `T`.

**`else unknown`.** Whenever `else unknown` is used, we perform these checks:

- The `when` expression has a subject,
- The type of the subject is non-exhaustive (as defined above),
- The branches up to that point cover _all_ cases _visible_ 
  and _not deprecated_ in that use site.

_Additional examples._ We fact that `else unknown` talks about the visible and
not deprecated branches allows us to cover other scenarios with this proposal.

1. The existing workaround of using a less visible inheritor in a sealed class,

    ```kotlin
    sealed interface Version {
        data object VERSION_0_9 : Version
        data object VERSION_1_0 : Version
        private data object Else : Version
    }

    when (version) {
        VERSION_0_9 -> ...
        VERSION_1_0 -> ...
        else unknown -> ...
    }
    ```

2. Dealing with entries or inheritors marked as deprecated.

    ```kotlin
    @Extensible enum class Version {
        @Deprecated(level = DeprecationLevel.ERROR, message = "No beta versions") VERSION_0_9,
        VERSION_1_0
    }

    when (version) {
        VERSION_1_0 -> ...
        else unknown -> ...
    }
    ```

**`expect` and `actual`.** As defined above, `expect` enum and sealed classes
should be considered non-exhaustive. Note that this is already the case in
Kotlin, since platforms may add new entries or inheritors.

If the `expect` class is marked as `@Extensible`, then _any_ `actual` 
class should be marked as such.

If the `expect` class is not marked as `@Extensible`, then `actual`
classes may freely choose to mark it as such or not. In particular, you
may actualize a class with a `@Extensible` sealed class.

## Comparison to other languages

Swift is one of the few languages to take an extensible-first stance at 
enumerations. If you want to indicate that an enumeration may not get additional
value in the future, you mark it as
[`@frozen`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0192-non-exhaustive-enums.md).
We have investigated this possibility, but unfortunately it would cause too
much breakage in the ecosystem.

Several other languages provide features close to the one in this proposal.
Rust features a
[`[non_exhaustive]` attribute](https://doc.rust-lang.org/reference/attributes/type_system.html#the-non_exhaustive-attribute).
However, there's no equivalent to `else unknown`.

> [!TIP]
> Interestingly, Rust's attribute is also applicable to structs
> (which roughly correspond to Kotlin's data and value classes).
> The reason is that in Rust you can create a value of a struct by listing
> the values of all the fields — which should be forbidden if it's possible for
> the struct to get more fields in the future. This is not a problem in Kotlin,
> since instances are created via constructors, and a class may create several
> constructors to keep backward compatibility.

In a similar fashion,
in Zig a [`_` case](https://ziglang.org/documentation/0.17.0/#Non-exhaustive-enum)
can be added to an enum to make it non-exhaustive. Furthermore,
`_` is equivalent to `else unknown` (catch-all is done with `else`).

TypeScript is an interesting case, because unions are used much more commonly
than in other languages, with enums being defined as just the union of a few
literals. The open-ended union pattern has emerged (
[source 1](https://charpeni.com/blog/open-ended-unions-and-autocomplete-with-typescript),
[source 2](https://raulmelo.me/en/blog/define-string-literal-types-intellisense-ts/)
).

```ts
interface User {
  role: 'admin' | 'writer' | string
}
```

The most extreme case of extensibility is given by OCaml.
OCaml has [extensible variants](https://ocaml.org/manual/5.5/extensiblevariants.html),
in which additional cases may be added even in different points of the
application. Extensible variants are used, among others scenarios, to model
exceptions in OCaml: new kinds of exceptions become new cases of the
`exn` type.
[Polymorphic variants](https://ocaml.org/manual/5.5/polyvariant.html) reify
the notion of a case into the type system. In the example below we define
a function from three possible cases (`Number` even has an associated payload).

```ocaml
# let f = function `On -> 1 | `Off -> 0 | `Number n -> n;;
val f : [< `Number of int | `Off | `On ] -> int = <fun>
```

In the case of Kotlin, the restrictions imposed by target platforms in terms of 
extensibility means that it may only happen in the original enum or sealed class.