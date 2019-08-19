This is a short discussion about what 'monad' means in the C# world.  This makes some assumptions about the reader in that this isn't [_Yet Another Monad Tutorial_](https://www.google.com/search?q=yet+another+monad+tutorial&oq=yet+another+monad+tutorial&aqs=chrome..69i57.1142j0j7&sourceid=chrome&ie=UTF-8), it's coming from the point-of-view that you've used `Option`, `Seq`, `Either`, etc. and you used them with LINQ, and you kind of get that this is all to do with monads and the `Bind` function (and `Select`, `SelectMany`), but you're not quite sure how real this is in _C# world_.  And is using LINQ for this purpose a hack?

So, to start this off, it's worth looking at Haskell, which is a language built around monads.  They're used to partition off side-effects, as well as simplify common tasks like control flow, carrying state contexts through the stack, etc.

If you look at the definition of the [monad type-class](https://hackage.haskell.org/package/base-4.12.0.0/docs/Control-Monad.html#t:Monad), you'll see something like this:
```haskell
    class Monad m where
        (>>=)       :: m a -> (a -> m b) -> m b
        return      :: a -> m a
        fail        :: String -> m a
```
I've stripped out a lot of the unnecessary stuff to leave us with the core defintion.

`(>>=)` is the _bind operator_, so we'll call that the `bind` function from now on.

If you've never spent any time with Haskell, then this might not make a lot of sense.  An imaginary C# version might look like this:
```c#
    public interface Monad<M<A>>
    {
        static M<B> Bind<B>(M<A> ma, Func<A, M<B>> f);
        
        static M<A> Return(A value);

        static M<A> Fail(string error);
    }
```
The reason I say "imaginary" is because the monad _type-class_ requires higher-kinded types, which C# does not have.  The `M<A>` isn't possible, because it's only possible to parameterise the lower kind: `A`, the `M` part - the higher kind - can't be parameterised.  

Also, interfaces can't define `static` members.  `return` is used to construct monads, but that's not possible with C# interfaces.

Regardless, let's imagine what _could_ happen if C# did support those features:
```c#
    public class MOption<A> : Monad<Option<A>>
    {
        public static Option<B> Bind<B>(Option<A> ma, Func<A, Option<B>> f) =>
            ma.Match(Some: f, None: None);

        public static Option<A> Return(A value) =>
            Some(value);

        public static Option<A> Fail(string _) =>
            None;
    }
``` 
Without filling in the implementation, you could see how the `M` becomes `Option`, the `A` stays parametric.  And so this would create an _implementation_ of `Monad` for `Option`.  

You could do one for `Seq<A>`:

```c#
    public class MSeq<A> : Monad<Seq<A>>
    {
        public static Seq<B> Bind<B>(Seq<A> ma, Func<A, Seq<B>> f)
        {
            return Seq(Yield());

            IEnumerable<B> Yield()
            {
                foreach(var a in ma)
                {
                    foreach(var b in f(a))
                    {
                        yield return b;
                    }
                }
            }
        }

        public static Seq<A> Return(A value) =>
            Seq1(value);

        public static Seq<A> Fail(string error) =>
            Empty;
    }
``` 
And so by doing this for any type you retrospectively give types like `Option` and `Seq` (which are just data-types) additional traits.  In this case the trait of being a monad.  This is known as _ad-hoc polymorphism_ (because you're defining aspects of the type _after-the-fact_), and works differently to inheritance and parametric polymorphism.  By filling in the contract of a type-class the data-type gains _features_.

Continuing with our imaginary version of C#, we could then write a function:
```c#
   M<int> Add<M>(M<int> ma, M<int> mb) where M<int> : Monad<M<int>> =>
       M<int>.Bind(ma, a => 
       M<int>.Bind(mb, b => 
       M<int>.Return(a + b)));
```
This is a polymorphic function that would work with **any** monad and add the bound values together before putting the result back into a new version of that monad.  And so, with higher-kinded types it's possible to get _super generic_ and write functionality once that would work over `Option`, `Either`, `Try`, `Task`, `Seq`, etc.

But C# doesn't have higher kinds - it seems there's a possible proposal going on in the Roslyn project, but right now it's not there.  This is what the _special_ methods `Select` and `SelectMany` are for.  They're a bit of a hack by the C# language team to give C# developers _most_ of the benefits of monads.  

The unfortunate missing feature is the ability to define a function that can take _any_ monad (like `Add` above), or to build a type that is constrained to have monadic components.  Instead we need to know the type of monad we're working on at all times.  

In practice this isn't such a big problem, especially for most development - it becomes a bit of a problem if you're writing a library (like [language-ext](https://github.com/louthy/language-ext)) and you'd rather not write the same function N times for N different monads, or you want other people to be able to use your code with the monads they define.  

## LINQ

`Select` and `SelectMany` allow you to give a data-type the traits of being a monad.  Which then allows it to be used in LINQ expressions.  What's interesting is how similar LINQ is to _do notation_ (which is the convenient way of working with monads in Haskell).

First the LINQ way:
```c#
   from a in optionA
   from b in optionB
   select a + b;
```
Next the Haskell way:
```haskell
   a <- optionA
   b <- optionB
   return (a + b)
```
What may start to clear in your head is that `a` is _in_ `optionA` and `b` is _in_ `optionB`.  The `in` and `<-` operators are very clearly saying _"get the value out of the thing on the right an put it into the var on the left"_.

Another interesting fact is that `select` in LINQ is `return` in Haskell.  Remember the original definition of a Haskell monad:

```haskell
    class Monad m where
        (>>=)       :: m a -> (a -> m b) -> m b
        return      :: a -> m a
        fail        :: String -> m a
```

See that `return` takes an `a` and puts it into a monad `m a`.  And so the `from ... in ...` and the `... <- ...` can be seen as: taking the value out of the monad.  The `return` and `select` can be seen as wrapping the value back up into a monad.  

So, are the C# implementations _really_ monads?  Yes and no.  They behave like monads in Haskell, yes.  But there's a ton of super generic programming that C# cannot do due to the lack of higher-kinds, so no.

Is using LINQ in this way a hack?  Absolutely not.  LINQ has been purposefully engineered for this exact functionality.  We could call it _'monads light'_.


## But

There's a bit more to this though.  C# can almost do higher-kinds.  This _is_ bending the language, and I certainly wouldn't recommend using this approach too much, but we can almost do type-classes and class-instances (the implementations):
```c#
    public interface Monad<MA, A>
    {
        MB Bind<MonadB, MB, B>(MA ma, Func<A, MB> f) 
            where MonadB : struct, Monad<MB, B>;

        MA Return(A value);

        MA Fail(string value);
    }
```
The interface above defines a slightly less strict monad (less strict because the return type of `Bind` could be any monad).  We can now define the implementation:
```c#
    public struct MOption<A> : Monad<Option<A>, A>
    {
        public MB Bind<MonadB, MB, B>(Option<A> ma, Func<A, MB> f) 
            where MonadB : struct, Monad<MB, B> => 
            ma.Match(
                Some: f, 
                None: () => default(MonadB).Fail(""));

        public Option<A> Return(A value) => 
            Some(value);

        public Option<A> Fail(string value) =>
            None;
    }
```
What does the `Add` function now look like?

```c#
   MI Add<MonadInt, MI>(MI ma, MI mb) where MonadInt : struct, Monad<MI, int> =>
       default(MonadInt).Bind(ma, a => 
       default(MonadInt).Bind(mb, b => 
       default(MonadInt).Return(a + b)));
```
Now that can be called with any monad that has a bound type of `int`:
```c#
    var ma = Some(10);
    var mb = Some(20);
    var mc = Add<MOption<int>, Option<int>>(ma, mb);
```
And so it can be done.  And it can be type-safe and without hacks.  But it can't be used with LINQ.  It's also quite ugly to look at... if you squint at the `Add` function implementation you can see the two `Bind` lines are the `from ... in ...` parts and the `Return` line is the `select` part.

It's really not worth going the super generic route unless it's going to seriously save some typing and result in more robust code.  It's not easy to read or follow and will confuse most C# devs.  Hopefully we'll see higher-kinds in C# proper one day, but in the mean-time stick with bespoke monads that use `Select` and `SelectMany` and work with LINQ.  Luckily [all the hard work is already done](https://github.com/louthy/language-ext/tree/master/LanguageExt.Core/DataTypes) :)