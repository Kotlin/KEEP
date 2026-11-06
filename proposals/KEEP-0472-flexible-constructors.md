# Flexible constructor bodies

> Part of the [_Better immutability_](./KEEP-0453-better-immutability-value-classes-motivation.md) project

* **Type**: Design proposal
* **Authors**: Alejandro Serrano Mena
* **Contributors**: Marat Akhin, Pavel Kunyavskiy, Youssef Shoaib, Michail Zarečenskij 
* **Discussion**: 
* **Related YouTrack issue**: 
* **Status**: Public discussion

## Abstract

This proposal introduces new places in which a constructor may call its
`super` constructor or another `this` constructor, apart from the header.
This unlocks the possibility of executing some validation logic or
pre-processing of the arguments before the instance construction takes place.
This proposal aligns with [JEP 513](https://openjdk.org/jeps/513) in the JVM
platform.

## Table of contents

* [Abstract](#abstract)
* [Table of contents](#table-of-contents)
* [Motivation](#motivation)
* [Proposal](#proposal)
  * [Prologue and epilogue](#prologue-and-epilogue)
  * [The meaning of `this`](#the-meaning-of-this)
  * [From concise to flexible syntax](#from-concise-to-flexible-syntax)
  * [Compilation scheme](#compilation-scheme)

## Motivation

Whenever the constructor of class executes, the very first thing it must do
is call its parent constructor, or another constructor of the same class.
As opposed to other languages, Kotlin makes this restrictions part of the
[constructor syntax](https://kotlinlang.org/spec/declarations.html#constructor-declaration):

- For primary constructors, the declaration of which is the parent class is 
  intertwined with the arguments to its constructors,
- For secondary constructors, the header must directly reference the primary
  constructor using `this`, or `super` if no primary constructor exists.

```kotlin
abstract class Thing(val name: String)

class Hammer(val size: String) : Thing("$size hammer") {
    init {
        require(size.isNotEmpty())
    }

    constructor() : this("normal")
    constructor(sizeInCm: Int) : this(if (sizeInCm > 10) "big" else "small")
}
```

This approach is really concise, but fails short in two places. First,
it requires all computation to appear _directly_ as constructor arguments.
In the secondary constructor above, a local variable to compute the size may
lead to better readability.

Second, it forces validation of the arguments to happen _after_ the instance
had been constructed. In the example above, a call `Thing("")` could signal
a problem much earlier. This doesn't only lead to less waste of resources,
but also allows errors to appear much closer to the class being constructed.

With this proposal, the example above could be rewritten as follows.

```kotlin
class Hammer(val size: String) : Thing {
    init {
        require(size.isNotEmpty())
        super("$size hammer")
    }

    constructor() : this("normal")

    constructor(sizeInCm: Int) {
        val size = if (sizeInCm > 10) "big" else "small"
        this(size)
    }
}
```

**Concise syntax gets in the way.** Unfortunately, the nice syntax in Kotlin
also brings additional difficulties to this proposal. Initialization of a class
is scattered across:

- Class or constructor headers,
- Member property initializers,
- `init` block,
- Bodies of secondary constructors.

**Relation to value classes.** The JVM mandates fields in 
[value classes](https://openjdk.org/jeps/401) to be
[strictly initialized](https://openjdk.org/jeps/539).
This requirement can only be satisfied if the `super` constructor is called
_after_ the fields are initialized.

[Full value classes](./KEEP-0454-better-immutability-value-classes-MFVC.md)
satisfy those requirements _by design_. This proposal, however, provides a
more systematic way to understand those restrictions; and potentially loosen
some of those restrictions in the future.

**No explicit strict initialization**. 
This KEEP does not give a general solution to 
[strict initialization](https://openjdk.org/jeps/539).
In particular, there's no way to mark that a certain property ought to be
strictly initialized, other than in value class instances.
As a result, no changes to the property initialization analysis are required.

## Proposal

**Delegated constructor calls.** For reference, we call 
[_delegated constructor call_](https://kotlinlang.org/spec/syntax-and-grammar.html#grammar-rule-constructorDelegationCall)
to what may currently appear after the `:` in a secondary constructor.

```kotlin
constructorDelegationCall:
  ('this' | 'super') {NL} valueArguments
```

Although referred to as "calls", delegated constructor calls count as
_statements_ for language purposes.

**Placement of delegated constructor calls.** Those calls may appear:

- After the `:` in secondary constructor calls (as currently allowed),
- Inside an `init` block,
- Inside the body of a secondary constructor.

**Top-level.**
The **first top-level** call with `this` or `super` as callee is taken to be the
delegated constructor call (starting with the constructor header).
Such call marks the frontier between the [prologue and epilogue](#prologue-and-epilogue).

> [!NOTE]
> That means that understand which is the delegated constructor call is
> merely _syntactic_, no resolution needs to take place.

**One delegation per constructor.** For every (primary or secondary) constructor,
there must be at most one of:

- Constructor call in the header of the class (for primary)
  or in the header of the secondary constructor,
- For primary constructors, delegated constructor call in all `init` blocks,
- For secondary constructors, delegated constructor call in its body.

**Primary constructor via `init`.** If a delegated constructor call appears
in an `init` block, then the class _has a primary constructor_ for all purposes
of the language. Such delegated constructor call must always be `super`.

**Secondary constructor bodies.** The same rules about delegation in secondary
constructors still apply:

- If the class has a primary constructor, then secondary constructors may only
  delegate to the primary constructor or other secondary constructor;
  in both cases using `this`,
- If the class has no primary constructor, secondary constructors may delegate
  to either the parent constructor using `super`, or another secondary constructor
  using `this`.

**Only flexible secondary constructor.** If the class has _no_ primary constructor,
and _at least one_ of the secondary constructors uses a delegated constructor call
_within its body_ (as opposed to within the header), then it is not allowed to:

- Perform member property initialization,
- Introduce `init` blocks.

The reason is the inherent ambiguity of when those initializations take place.

### Prologue and epilogue

Since the instance is not constructed until you return from the `super` or
`this` delegated constructor call, we need to introduce restrictions to what
can be done before that point. For specification purposes:
- the **prologue** consists of the statements before and including the
  delegated constructor call and its arguments,
- the **epilogue** consists of the statements after such call,
  or of all statements if the constructor call appears in the header.

> [!NOTE]
> Those restrictions must only be checked when a delegated constructor call
> is present, as opposed to when constructor are called in the header.
> [Below](#from-concise-to-flexible-syntax) we describe why this is the case
> by translating the header syntax to flexible syntax, and checking that the
> restrictions hold by design.

**No `this` or `super`.** The instance being constructed may not be referenced
implicit or explicitly (via [`this`](https://kotlinlang.org/spec/expressions.html#this-expressions) 
or [`super`](https://kotlinlang.org/spec/expressions.html#super-forms) expressions),
except for the those described below as _prologue checks_.

Note that this restriction has a lot of consequences:

- Properties may not be read (although in most cases you want to refer to
  constructor parameters instead),
- Property delegation is severely limited, since it required passing `this`,
- Only calls to companion (or static) methods are allowed.

> [!WARNING]
> As discussed in [_The meaning of `this`_](#the-meaning-of-this), a `this` 
> from an enclosing instance may be available.

**Custom and open setters.** Custom setters must be forbidden during the prologue,
since they may directly or indirectly reference the full instance being 
constructed. Open (including abstract) setters must be forbidden, since we 
cannot guarantee their implementation.

**Prologue checks.** The compiler must ensure during the prologue, the only
members that can be accesses through `this` are setters of properties:

- with a [_backing field_](https://kotlinlang.org/spec/declarations.html#getters-and-setters),
- without a custom or open (including abstract) setter.

In other words, properties for which calling the setter is equivalent to setting
the backing field directly.

Furthermore, if the class has a primary constructor, properties with an
initializer may _not_ be set in secondary constructors.

> [!WARNING]
> The compiler must ensure that whenever the same name refers to a constructor
> parameter and to a property name, the first is chosen for getting a value,
> and the second one for setting a value.

> [!NOTE]
> This scope coincides with the [early construction context](https://openjdk.org/jeps/513#Early-construction-contexts)
> in JEP 513, which states:
>
> > [...] code in an early construction context must not use this, either explicitly or implicitly, to refer to the current instance or access fields or invoke methods of the current instance. The only exception to this rule is that such code may use simple assignment statements to fields declared in the same class, provided that the declarations of those fields do not have initializers [...]

### The meaning of `this`

Delegated constructor calls look like function calls. For that reason, they
may be confused with other kinds of expressions with similar syntax, such as
`invoke` calls.

Note that in principle there's no ambiguity, since:

- a `this` or `super` call appearing at the beginning of a constructor header
  always refers to the constructor in the same or parent class,
- if such call does not appear in the header, then  the first `this` or `super`
  represents a delegated constructor call, and any other calls with `this` 
  as callee refer to an `invoke` call.

```kotlin
class A(x: Int) {
  operator fun invoke(x: String) {}

  constructor() {
    this(listOf(1, 2, 3)) // delegated constructor call => error
    this("OK")            // call to invoke => OK
    this(5)               // call to invoke => error
  }
}
```

Calls to `this` or `super` that do not appear in the top-level are resolved
as usual. For example, `this` may refer to the enclosing class dispatch receiver.

```kotlin
open class Base(x: Int)

class Outer {
  inner class Inner: Base {
    constructor() : super(this())  // 'this' cannot be a delegated constructor call
  }
  operator fun invoke(): Int = 5
}
```

And the following piece of code gives _two_ separate errors:

1. No delegated constructor call (since both calls to `super` are nested),
2. `super` may not appear as a callee (since it is resolved normally).

```kotlin
class Example(condition: Boolean) : Base {
    init {
        if (condition) super(1) else super("hello")
    }
}
```

### From concise to flexible syntax

**Primary constructors**. The syntax for calling the parent constructor before
this proposal can be rewritten by:

1. Expand primary constructor properties into a constructor parameters
   and actual properties initialized to those,
2. Include a delegated constructor call to `super`:
   - For non-value classes, before the block mentioned in (1),
   - For value classes, directly after the block mentioned in (1).
  
```kotlin
class Hammer(val size: String) : Thing("$size hammer") {
    init {
        require(size.isNotEmpty())
    }
}

// with delegated constructor call
class Hammer(size: String) : Thing {
    val size: String

    init {
        super("$size hammer")
        this.size = size
        require(size.isNotEmpty())
    }
}
```

```kotlin
value class Point(val x: Double, val y: Double) : Dimensional(x * x + y + y)

// with delegated constructor call
value class Point(x: Double, y: Double) : Dimensional {
    val x: Double
    val y: Double

    init {
        this.x = x
        this.y = y
        super(x * x + y + y)
    }
}
```

Note that in this regard, value classes are more faithful to the order in which
declarations appear in the source code. Furthermore, since the only properties
with backing fields allowed in a value class are the primary ones, all
_prologue checks_ are satisfied by design.

**Secondary constructors.** In this case, the code is rewritten by placing
the constructor call in the header at the beginning of the body.

### Compilation scheme

**Java Virtual Machine.** The rules for safe object initialization in the JVM
already account for flexible constructors for a long time. In fact, we could
even allow for different invocations of the constructor if we could prove that
there is exactly one for each potential execution path — a potential extension
of this proposal.

**Java/TypeScript.** Both [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/constructor)
and [TypeScript](https://www.typescriptlang.org/docs/handbook/2/classes.html#constructors)
require calling `super` before any access to `this` _even for setting fields_.
As a result, we need to transform the constructor to carry the fields set
in the prologue to the parent constructor.

```kotlin
value class Person(val name: String, val age: Int) : Something {
    init {
        require(age > 0)
        super()
    }
}

// with delegated constructor call
value class Person(name: String, age: Int) : Something {
    val name: String
    val age: Int

    init {
        this.name = name
        this.age = age
        require(age > 0)
        super()
    }
}
```

```typescript
class Person extends Something {
  constructor(name, age, self = {}) {
    self.name = name;
    self.age = age;
    require(self.age > 0);
    super(self);
  }
}

class Something {
  constructor(self = {}) {
    Object.assign(this, self);
  }
}
```

**Native and WebAssembly.** Those targets may need to introduce changes in the
compilation strategy. But unlike JVM and JS/TS, these platforms do not introduce
additional restrictions to be accounted for in this proposal.