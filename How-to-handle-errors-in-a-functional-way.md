### Table of contents

* [Background](#background)
  * [Example](#example)
* [Optional results](#optional-results)
* [Alternative value types](#alternative-value-types)
  * [`Either<L, R>`](#eitherl-r)
  * [`null`](##null)
* [The `Error` type](#the-error-type)

# Background

In C# we have exactly one (official) way of handling errors: _exceptions_. Unfortunately exceptions are not declarative - that is, we can't tell from a function's type-signature whether it throws an exception. The exceptions are an unknowable side-effect that is not represented in the co-domain of the function.

A few definitions before we continue:

* **Domain**: The set of all input values to a function 
  * That means all of the arguments and, for lambdas, any 'outer' variables that fall in-scope (known as 'free' variables).
* **Co-domain**: The set of all return values from a function
  * This is simply captured by the return-type for any function.
* **Function**: I will use the term 'function' in the mathematical sense: a process that takes input arguments and must return a result
  * Both static methods and instance methods are functions if they have a return type.  
  * Instance methods are just functions with an additional `this` parameter!

In _pure Functional Programming_ (pFP) we expect functions to be _pure_.  Pure functions have no side-effects, or indeed any effects at all other than mapping the domain to a co-domain.  That is, for all values in the domain of a function there should be a value in the co-domain.  And, in the process, we should leave no trace on the world or have depended on any global state.

If we have no value to map to in the co-domain then we can't return a value and therefore must throw an exception, or worse, return no value at all.  For pFP this is bad, we should always return a value as we work with expressions all the time and a function that doesn't return a value is a procedure: we're not here to write procedural code.  This is why exceptions exist in C# - there is no way to easily augment the co-domain with an error and have that propagate through the system.  

> *In pFP we need some way of augmenting the co-domain with a failure-value to enable the authoring of _pure functions_.*

What we gain from imposing these pFP constraints on ourselves is genuine, leak-free, composition. If we compose two pure functions into a new function; that resulting function will also be pure.  This is the pFP super power that leads to fewer bugs, easier refactoring, easier optimisation, faster feature addition, improved code clarity, parallelisation for free, and less cognitive load on ourselves.

## Example

When we see signatures like the one below:

```c#
int ParseInt(string text)
```

We know that something else must be going on.  It is clearly possible to construct a `string` that can't be parsed into an `int` (`ParseInt("Hello, World")` for example).  And therefore the signature is hiding something.  _It is not declarative_.  

A good way to think about pure functions is as a big switch expression: from the domain to the co-domain.  Imagine something like this:

```c#
bool IsEven(uint value) =>
    value switch
    {
        0 => true,
        1 => false,
        2 => true,
        3 => false,
        4 => true,
        5 => false,
        ...
    }
```
Of course, if we continued, that would be the world's biggest switch expression! But the point should be clear: every domain value must map to a co-domain value. 

Often in functional languages, you'll see function types written like this: `Int -> Bool` (with an arrow between each argument type and the final type being the return type). That arrow is meant to mean: _"Int implies Bool"_.  It doesn't mean _"Int implies Bool, oh, and maybe an exception, and perhaps some global state changes, and ..."_

In the case of the `ParseInt` function, we talked about earlier, we can imagine that the implementation would be something like this:
```c#
static int ParseInt(string text)
{
    // Throw if the text is empty
    if(text.Length == 0) throw new ArgumentException();
    
    // Prepare to parse
    var len = text.Length;
    var mul = raise(len);
    var val = 0;

    // Parse each character. If it's a digit, then build up the number. 
    // Otherwise, throw because we can't continue
    foreach (var ch in text)
    {
        if(ch is < '0' or > '9') throw new ArgumentException();
        val += (ch - '0') * mul;
        mul /= 10;
    }
    return val;
    
    static int raise(int power)
    {
        // Find the power of 10 for index value 
        var x = 1;
        for (var i = 1; i < power; i++) x *= 10;
        return x;
    }
}
```
That will parse a `string` of text into an `int` as long as the characters are all digits.  If we have an empty string or any non-digit character then it will throw an exception.  Exceptions are side-effects, so we want to get rid of them and we want to move the 'failure' into the co-domain.

_We can do better!_

# Optional results

The first, and most basic type, for augmenting our co-domain, is `Option<A>`.  `Option<A>` is a little bit like `Nullable<T>` in that it augments the set of possible values with a value that means 'no value'.  That extra value is called `None` for `Option<A>` and is `null` for nullables.

```c#
using static LanguageExt.Prelude;

Option<int> mx = Some(123);  // We have a value
Option<int> my = None;       // We have no value 
```
That means we can return `None` whenever we can't continue processing (where in the past we would have thrown an exception).

For example, with natural numbers (`uint`), you could imagine that we augment the set of values like so:

```c#
    0, 1, 2, 3, ..., uint.MaxValue, None
```
And that's what `Option<A>` is, it's `A + None`, it models a [discriminated-union](https://en.wikipedia.org/wiki/Tagged_union) - also known as a 'sum type' (because we sum up the possible states that the type can be).  With `Option<A>` we've added one more possible state to `A`.

Let's update the function signature for `ParseInt`:
```c#
Option<int> ParseInt(string text)
```
This is now declarative.  A programmer who's never seen this function before won't have to go and look at the source-code to see what happens if `text` can't be parsed into an `int`.  It's obvious.  It also gives confidence that this function is unlikely to throw an exception (for non-exceptional reasons anyway)!

> Obvious code that can only work one way reduces the cognitive load on the programmer. We owe it to ourselves to make our lives easier, especially as code-bases grow ever larger and more complex. We need coping strategies that acknowledge that we're not gaining any more grey matter any time soon!

Let's refactor the `ParseInt` function to be more functional and less imperative.  

First, let's make a new type for representing digits (values from `0` to `9`).

```c#
public readonly struct Digit
{
    public readonly int Value;
    
    Digit(int value) => 
        Value = value;

    public static Option<Digit> Make(int value) =>
        value is >= 0 and <= 9
            ? new Digit(value)
            : None;

    public static implicit operator int(Digit digit) =>
        digit.Value;
}
```
This is good practice when authoring declarative functional solutions, because everything is about functions and how they 'talk to us'.  `Digit` means something that a plain old `int` doesn't.  It also allows us to narrow down the domain and co-domain of any functions we write.  This narrowing down of the domains means there are fewer states your function can be in and fewer resulting paths your code can go down after you've got a result from a function. *This reduces the complexity of your code!*

We have a constructor function called `Digit.Make` that returns an `Option<Digit>`.  That means the total set of resulting values are:
```c#
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, None
```
That's certainly fewer states than the 4,294,967,296 values that an `Option<int>` would hold.

Let's continue replacing the imperative implementation with a functional one:
```c#
Option<int> ParseInt(string text) =>
    from digits in ParseDigits(text)
    from number in MakeNumberFromDigits(digits)
    select number;

Option<Seq<Digit>> ParseDigits(string text) =>
    toSeq(text)
        .Traverse(c => ParseDigit(c))
        .As();

Option<Digit> ParseDigit(char ch) =>
    char.IsDigit(ch) 
        ? Digit.Make(ch - '0') 
        : None;

Option<int> MakeNumberFromDigits(Seq<Digit> digits) =>
    digits.IsEmpty
        ? None
        : digits.FoldBack(
            (Total: 0, Scalar: 1), 
            (state, digit) => (Total: state.Total + digit * state.Scalar,
                               Scalar: state.Scalar * 10)).Total;
```
Not only is the code smaller than before (barring the `Digit` definition), it's now much more declarative.  We've split the previous function into four new functions.  Each function stands alone and completely declares its input and output types (and is available for other adventures in composition).  They also don't have any undeclared side-effects (apart from potential arithmetic overflows, but I'll leave that out for now).  

The LINQ expression in `ParseInt` also highlights the 'short circuiting' behaviour of the `Option` type. *This is fundamental to how we manage errors in pFP.* If `ParseDigits` returns `None` then there's no value to assign to `digits` and so the `Option` type aborts the expression, returning `None` for the whole thing.  This is like `null` checking for free. 

> 'Free' as is in you don't have to check for `None` manually and you can't make a mistake by forgetting to check for `None` (unlike `null` where it's still possible to get a null-reference exception)

If we remove the implementations and present the four function prototypes on their own, then I would argue that they're all declarative and self documenting.  There would be no need to 'look inside' to find out what they do:

```c#
Option<int>        ParseInt(string text);
Option<Seq<Digit>> ParseDigits(string text);
Option<Digit>      ParseDigit(char ch);
Option<int>        MakeNumberFromDigits(Seq<Digit> digits);
```

This technique of making small composable functions is a trait of pFP.  We want a declarative wrapper around a pure expression.  This allows us to use them as the building blocks of larger (also pure) functions.

The really nice thing is how readable `ParseInt` has become:
```c#
Option<int> ParseInt(string text) =>
    from digits in ParseDigits(text)
    from number in MakeNumberFromDigits(digits)
    select number;
```
Not only is the prototype obvious, so is the function body.  

We could make it even more terse:
```c#
Option<int> ParseInt(string text) =>
    ParseDigits(text).Bind(MakeNumberFromDigits);
```
Which really drives home the nature of pure functional composition.  

_Anyway, back to error handling ..._

# Alternative value types

When we see a function like `ParseInt`:
```c#
Option<int> ParseInt(string text)
```
We could read the return-type slightly differently:

```c#
(None | int) ParseInt(string text)
```
This obviously isn't valid C#, but it hints at a general idea.  We can return _EITHER_ an `int` _OR_ a `None` value.  So the `Option` type has OR semantics.  What would happen if we chose something other than `None`?  That's where the `Either` type comes in...

## `Either<L, R>`

This type will return _EITHER_ an `L` _OR_ an `R`.  `L` is for `Left` and `R` is for `Right`: named because of their order in the type, but also 'right' is a synonym of 'correct' and so the `R` value is the 'correct' value and the `L` value is the 'failure' value.

There is no obligation to follow the `L` and `R` fail/correct convention.  There's no obligation for the types to represent anything other than *'there are two possible result values - and you only get one of them'*.  It is a general case sum-type with two generic cases.  In fact `Either<A, B>` can be thought of as just as fundamental as the tuple type: `(A, B)`.  In fact they are the dual of each other:

* The tuple type `(A, B)` can hold and `A` **and** `B`
* The either type `Either<A, B>` can hold an `A` **or** `B`
* So tuple represents AND and either represents OR.  

The more you dig into functional programming the more type-theory, lambda calculus, logic, and category-theory starts raising its head above the parapet. You don't have to know any of those subjects to use pFP effectively, but what I like is that it hints at an underlying truth or correctness to what we're doing.  This quote from [Philip Wadler](https://en.wikipedia.org/wiki/Philip_Wadler) is particularly telling:

> _"But what I do think is let’s say that we tried to communicate with aliens, we’ve done that, right? The Voyager, I think it was, had a plaque on it, trying to communicate with aliens. And you might try to communicate by sending a computer program and maybe we could send a program and see if aliens would be able to decipher it, that might work, or it might not, maybe they would just find that too hard. I think if we sent them a program written in lambda calculus, they would be able to decipher it, that they would probably have gotten to the point where they had discovered lambda calculus as well, because it is so fundamental and that they’d have a much easier time deciphering that then deciphering something written in C."_

> _"And in fact, I go on, when I’m explaining this, to say even if you were in a different universe that say had a different gravitational constant or something like that, right? And scientists actually talk about, they point out that the different constants of our universe are finely tuned. If they were a little bit different, matter wouldn’t have accumulated, you wouldn’t have life, there’d be nobody here to observe the universe. Oh, maybe that’s why they’re so finely tuned because we’re here to look at the universe and wonder about it. So they think about, well maybe there are other universities where there are different. I can’t conceive. Maybe it’s just the limitation of my own abilities that’s quite possible, but I can’t conceive of any kind of universe where you don’t have the fundamental laws of logic and therefore where you don’t have lambda calculus, which is isomorphic to the fundamental laws of logic."_

> _"And so, yeah, so the way I put this is by saying you can’t call lambda calculus a universal programming language because calling it a universal programming language is too limiting, right? It works in all universes not just in one universe. And I tried to come up with a word for it and I couldn’t eventually, somebody suggested the word to me, omniversal."_

However, the type is also a [`Functor`](https://paullouth.com/higher-kinds-in-c-with-language-ext-part-2/). [`Applicative`](https://paullouth.com/higher-kinds-in-c-with-language-ext-part-4-applicatives/), and a [`Monad`](https://paullouth.com/higher-kinds-in-csharp-with-language-ext-part-7-monads/) - which does have short-cutting semantics.

With can think of `Option<A>` as being a more constrained `Either<L, R>`.  We can replace the `R` with `A` and we replace the `L` with `None`: `Either<None, A>`.  `None` isn't a type in its own right, so we can replace that with `Unit`.  `Unit` is the 'singleton type': it can hold exactly one value: `unit`.  So, `Unit` is isomorphic to `None` (also a singleton).

So if `Option<A>` is isomorphic to `Either<Unit, A>`.  Do we really need `Option<A>` at all?

Well, unfortunately, C#'s generic-type inference is poor.  We have two generic-types (`L` and `R`), but we're often only talking about one of them (`L` OR `R`).  There are a number of situations where the type system doesn't have enough information (or capability) to infer both `L` and `R`.  That makes the `Either` type a little bit more onerous to use than `Option`.  Not terrible, but if we have more focused types, we won't always have to incur that cost.

So because of those limitations, there are a number of convenience types like `Option<A>` (that already know their `L` type):

| Convenience Type | In `Either` form |
| --- | --- |
| `Option<A>` | `Either<Unit, A>` |
| `Fin<A>` | `Either<Error, A>` |
| `Try<A>` | `Either<Exception, A>` |
| `Validation<F, A>` | `Either<F, A> where F : Monoid<F>` |
| `Nullable<A>` | `Either<null, A>` |

These are your error-returning bread & butter types.  They can mostly be converted to each other (natural transformations) and each is useful for a slightly different reason: `Option` for simple 'it has failed' semantics, `Fin` for `Either` like behaviour but with the built-in `Error` type (which is used in many places, I'll talk about that next), `Try` to leverage its exception catching behaviour (it converts to a `Fin` internally), `Validation` for collecting multiple errors using its applicative behaviours.  

## `null`

And: `Nullable` (both for structs and references) for `Option` like behaviour but with language support.  When this library was created, it was very much trying to deal with [the `null` problem](https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/). Now that C# has the 'nullable references' feature we can be a bit more controlled about working with `null`.  

There are differences between `Option` and nullables.  One big one is that it supports both references and structs, whereas in C# the nullable system is a bit of a hack.  It's still possible to get null reference exceptions, or default-implemented structs if you're not careful.  So, I would still advise using `Option` for public interfaces, but internally nullables are ok and can have some minor performance advantages.

# The `Error` type

[TODO - document the internal Error type]

