## Combinators

The word "combinator" is used to describe functions whose result depends only on their parameters. That means there is no dependency on the outside world, and in particular no other functions or global value can be accessed at all.

In practice, this means that a combinator function is limited to combining its parameters in various ways.

We have already seen some combinators already: the `compose` function. On the other hand, a function like `Console.WriteLine`, although primitive, is not a combinator, because it has a dependency on the outside world (I/O).

### Combinator birds

Combinators are the basis of a whole branch of logic (naturally called "combinatory logic") that was invented many years before computers and programming languages. Combinatory logic has had a very large influence on functional programming.

To read more about combinators and combinatory logic, I recommend the book "To Mock a Mockingbird" by Raymond Smullyan. In it, he describes many other combinators and whimsically gives them names of birds. Here are some examples of some standard combinators and their bird names:
```c#
/// Identity function, or the Idiot bird
static A I<A>(A x) => x;

/// The Kestrel
static Func<B, A> K<A, B>(A x) => (B y) => x;

/// The Mockingbird
static Func<A, A> M<A>(Func<A, A> x) =>
    a => x(x(a));

/// The Thrush
static Func<Func<A, B>, B> T<A, B>(A x) => (Func<A, B> y) =>
    y(x);

/// The Queer bird
public static Func<Func<B, C>, Func<A, C>> Q<A, B, C>(Func<A, B> x) => (Func<B, C> y) => (A z) =>
        y(x(z));

/// The Starling
static Func<Func<A, B>, Func<A, C>> S<A, B, C>(Func<A, B, C> x) => (Func<A, B> y) => (A z) =>
    x(z, y(z));

/// The infamous Y-combinator, or Sage bird
static Func<A, B> Y<A, B, C>(Func<Func<A, B>, A, B> f) => (A x) =>
    f(Y<A, B, C>(f), x);
```
The letter names are quite standard, so if you refer to "the K combinator", everyone will be familiar with that terminology.

It turns out that many common programming patterns can be represented using these standard combinators. For example, the Kestrel is a common pattern in fluent interfaces where you do something but then return the original object. The Thrush is the pipe operation, the Queer bird is forward composition, and the Y-combinator is famously used to make functions recursive.

Indeed, there is a well-known theorem that states that any computable function whatsoever can be built from just two basic combinators, the Kestrel and the Starling.  If you have time to spare [I highly recommend adding this to your reading material](http://dkeenan.com/Lambda/).

## Combinator libraries

A combinator library is a code library that exports a set of combinator functions that are designed to work together. The user of the library can then easily combine simple functions together to make bigger and more complex functions, like building with Lego.

A well designed combinator library allows you to focus on the high level operations, and push the low level "noise" to the background. We've already seen some examples of this power in the examples in "why use language-ext" series, and the List module is full of them -- the `fold` and `map` functions are also combinators, if you think about it.

Another advantage of combinators is that they are the safest type of function. As they have no dependency on the outside world they cannot change if the global environment changes. A function that reads a global value or uses a library function can break or alter between calls if the context is different. This can never happen with combinators.

In language-ext there is a massive combinator library are available for parsing (the LanguageExt.Parsec library). We'll discuss and use combinators later in the series.
