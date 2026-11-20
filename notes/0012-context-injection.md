# Design Note: Class-wide context injection

* **Author**: Alejandro Serrano Mena
* **Discussion**: 

## Abstract

This document describes different use cases related to _injecting_ context
arguments within a class scope, different approaches to solving those problems,
and their trade-offs.

The goal is to spawn discussion within the community, and in particular to
understand whether the use cases are complete and realistic.

## Table of contents

* [Abstract](#abstract)
* [Table of contents](#table-of-contents)
* [Motivation](#motivation)
    * [Use cases](#use-cases)
* [Context blocks and inject statements](#context-blocks-and-inject-statements)
    * [Storing the values](#storing-the-values)
* [Context properties](#context-properties)
    * [Contextual classes](#contextual-classes)
* [Decorators](#decorators)
* [What next?](#what-next)

## Motivation

[Context parameters](../proposals/KEEP-0367-context-parameters.md) introduced
to Kotlin the possibility to pass values _implicitly_. Those so-called context
arguments should eventually be introduced ("injected") somewhere, and the
original approach was a single `context` function. This single approach was
already found quite rigid, leading to the development of
[explicit context arguments](../proposals/KEEP-0448-explicit-context-arguments.md).

Alas, the broader usage of context parameters in the Kotlin community has
shown that the an important use case is still badly supported: _class-wide_
context injection. The general pattern is as follows:

- During class construction a value is passed or constructed,
- That ought to be available as implicit value anywhere else in the class.

The best solution at this point is to inject the value at the beginning of
each function requiring it. This becomes boilerplate, and gets in the way of
refactoring.

```kotlin
class UserRepository(val db: DbService) {
    fun getById(id: UserId): User? = context(db) {
        // ...
    }

    fun getAll(): Sequence<User> = context(db) {
        // ...
    }
}
```

The goal of all approaches in this document is for `db` to be available
in the body of `getById` and `getAll`.

> [!NOTE]
> Parts of this discussion was already present in the original
> [_context receivers_ proposal](../proposals/KEEP-0259-context-receivers.md#scope-properties).

### Use cases

**Inject a primary constructor property.** The example above shows the primary
use case for this feature, namely making a primary constructor property
available in the scope of the class.

**Inject a stable property.** Sometimes the value we want to inject is not
coming directly from the primary constructor, but can be computed from them
once and for all. For example, if the class receives a broader `Context`.

```kotlin
class UserRepository(val context: Context) {
    val db = context.db
    // we want to inject 'connection'
}
```

In the first two cases we can count on the _stability_ of the property, that is,
on the fact that the value of the property does not change through time.
This means that the problem of "when do we evaluate the context" is not as
pressing: regardless of whether we evaluate once, or every time we need it,
the value is the same.

**Inject a general value.** We could go a step further and allow for any value
to be injected. For example, stating that we want to inject `context.connection`
in the example above.

An important problem to solve when injecting a general value is when are we
evaluating the expression, and eventually how do we store its value it we don't
want to repeatedly evaluate it.

The reason why we take the primary constructor case as primary use case is
that we can simulate the other two with it via additional constructors.
In the case of `UserRepository` this may look as follows.

```kotlin
class UserRepository private constructor(
    val context: Context,
    private val db: DbService
) {
    constructor(context: Context): this(context, context.db)
}
```

**Inject a changing value.** A separate use case appears in the intersection
of context parameters and frameworks for Dependency Injection (such as
[Spring](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html)
and those based on [JSR 330](https://jcp.org/en/jsr/detail?id=330)).
In this use case the values may not be available at construction time, but 
introduced later by the framework. 
In more concrete Kotlin terms, we are asking how such class-wide context
injection may work with `lateinit var`s (or mutable `var`s, in general).

```kotlin
public class UserRepositoryTest {
    lateinit var db: DbService

    @SetUp fun setup() {
        db = MockDb()
        insertMockData()
    }

    @Test fun getsAnExistingId() {
        // 'db' should be available here
    }
}
```

## Context blocks and inject statements

In this section we cover two approaches which share quite some similarities,
especially when dealing with unstable properties and general expressions.

The first approach generalizes the existing `context` function from working
only only inside a callable to also enclosing members.

```kotlin
class UserRepository(val db: DbService) {
    context(db) {  // <-- context block
        fun getById(id: UserId): User? { /* ... */ }
        fun getAll(): Sequence<User> { /* ... */ }
    } 
}
```

One potential downside of this first approach is that it forces members that
use the context argument to be nested.

The second approach makes injection a statement that introduces a value into
the implicit context until the end of the existing scope.

```kotlin
class UserRepository(val db: DbService) {
    inject db  // <-- inject statement

    fun getById(id: UserId): User? { /* ... */ }
    fun getAll(): Sequence<User> { /* ... */ }
}
```

There's a tension between both approaches in the syntactic level, stemming
from the fact that the context block requires a level of nesting, whereas the
inject statement does not.

1. This additional nesting could be seen as polluting the code. On the other
   hand, the inject statement can be easily missed during review.
2. With the context block you can delimit parts of the class where different
   values are in context. With the inject statement you have no other recourse
   than making it available until the end of the scope.

One variation of inject statements that suffers less from problem (1) is
allowing such statements only at the beginning of a scope. We refer to such
variation as _prologue inject statement_.

### Storing the values

As described in the [_Use cases_ section](#use-cases), there's an important
difference in dealing with stable properties, and dealing with other expressions.
In all cases, one possibility is to only allow such properties as arguments
to the context block or inject statement. If we restrict to prologue inject
statements, only primary constructor properties would be allowed.

For the case of context blocks, we may want to adhere to the behavior of the
`context` function as much as possible. That means that arguments to the block
should be executed _once_, which in turn means the result should be _stored_.

```kotlin
class UserRepository(context: Context) {
    context(context.db) {
        // ...
    }
}

// is equivalent to
class UserRepository(context: Context) {
    val __context_db = context.db

    context(__context_db) {
        // ...
    }
}
```

For the case of inject, we introduce an additional approach based on marking
the statement with `val` (execute once and store) and `var` (read at the 
beginning of each function).

```kotlin
class UserRepository(val db: DbService) {
    inject val db  // <-- inject statement once
    // ...
}

```kotlin
public class UserRepositoryTest {
    lateinit var db: DbService

    inject var db  // <-- inject statement each time
}
```

This latter approach suffers in readability, though. It is very unclear when
the variable is going to be read, since the context value is implicitly resolved
by the compiler.

## Context properties

Up to this point, we have kept the injection of a property and the declaration
of that same property completely separate. Why not declare them at the same time?

```kotlin
class UserRepository(inject val db: DbService) {
    fun getById(id: UserId): User? { /* ... */ }
    fun getAll(): Sequence<User> { /* ... */ }
}
```

> [!NOTE]
> Several proposals similar to this approach use `context` as the keyword.
> For that reason, we usually refer to it as "context properties".

As the previous approaches, context properties can be made to work with
primary constructor or general properties. Using it for general expressions
requires introducing a property to hold the value — but this could be seen as
the proper way to indicate how the value is actually stored.

```
class UserRepository(context: Context) {
    inject val db = context.db
    // ...
}
```

Alas, under a surface of simplicity — just mark an existing property with
`inject` or `context` — we find a sea of complexity regarding inheritance and
overriding of these properties.

The first question is what should happen with children of a class with a context
property. Should this context be directly available, should this behavior be
configurable?

```kotlin
abstract class DbOperations(inject val db: DbService) {
    // some generic database operations
}

class UserService(db: DbService): DbOperations(db) {
    // is 'db' available as implicit value?
}
```

The second question relates to making open properties part of the context.
Up to now, we have restricted ourselves to _stable_ properties since the
feature was mostly syntactic. However, it makes sense to define some general
operations that depend on a context to be provided afterwards.

```kotlin
interface UserService {
    inject val db: DbService

    fun getById(id: UserId): User? { /* ... */ }
    fun getAll(): Sequence<User> { /* ... */ }
}

class MockUserService: UserService {
    inject override val db: DbService = MockDbService()
}
```

If we allow open properties, we introduce yet another complication: is the
`inject`-ness status inherited from the parent class. In the example above,
what should happen if we don't write `inject` in the `db` property of
`MockUserService`?

### Contextual classes

The context receivers proposal goes a step further and introduces the idea
of [contextual classes](../proposals/KEEP-0259-context-receivers.md#contextual-classes-and-contextual-constructors).
In one go we could declare both a context parameter to the constructor, which
would be automatically visible as implicit value inside the whole class.
Contextual classes were actually implemented in the compiler, so this was the
main way to get class-wide injection during that phase.

```kotlin
context(DbService)
class UserRepository { /* ... */ }
```

Having context parameters in the constructor raised questions on top of the
existing overriding and inheritance once. In particular, Kotlin's succinct
constructor syntax leaves very little room to understand how to pass the
constructor context arguments (although it could be improved nowadays by
using explicit context arguments).

```kotlin
// how to turn the 'db' into a context parameter for the constructor?
class MoreConcreteUserRepository(db: DbService): UserRepository()
```

## Decorators

Up to this point the approaches have been very targeted towards the single
use case of injecting context arguments. If we look at the problem from another
perspective, all we want is to _wrap_ every function in the class within some
`context(...)` call. _Decorators_ are the usual name for such concept
(as seen in [Python](https://peps.python.org/pep-0318/),
[JavaScript](https://github.com/tc39/proposal-decorators), and
[TypeScript](https://devblogs.microsoft.com/typescript/announcing-typescript-5-0/#decorators)),
and can be simulated in languages with even stronger meta-programming
capabilities (such as Rust and Elixir).

The [context blocks](#context-blocks-and-inject-statements) described above
could be seen as one such decorator. However, note that if we want to go this
far, we need decorators _with arguments_. This again raises questions about
what is allowed as argument, and when values are evaluated and stored.

## What next?

Based on the trade-offs discussed above, it seems that the
_prologue inject statement_ is the best design. Even though it restricts the
class-wide usage to primary constructor properties, most of the other patterns
can be simulated (as described in [_Use cases_](#use-cases)).

It seems that this design strikes a balance between not requiring too much
nesting (in contrary to context blocks), while minimizing surprises (since
a more general inject statement could appear at any point in the code).