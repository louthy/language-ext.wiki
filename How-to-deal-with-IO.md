## Contents

* [Introduction](#introduction)
* [Pure World](#pure-world)
* [`Try<A>`](#trya)
* [`Reader<A>`](#readerenv-a)
* [`Aff` and `Eff` monad](#aff-and-eff-monad)
   * [Building a runtime](#building-a-runtime)

## Introduction

One of the main tenets of functional programming is to have no side-effects.  We do this by writing _pure_ functions.  

What are _pure_ functions? 

* Functions depend entirely on the arguments passed to them
* Functions don't cause side-effects (i.e. writing to a log, writing to a database, writing to a global variable, ...)
* Functions don't use external sources of global state (i.e. reading from a database, reading from a global variable, ...)
* Functions shouldn't throw exceptions

This clearly limits somewhat the ability to write useful programs.  Programs tend to need to update the state of the world to be considered viable.  So, how do we define this?

## Pure World

The most pure way to do this (don't do this, it's just an example of the principle), is to contain all 'global' state in a _world_, and then fold over it.

Imagine a single _pure_ `HandleEvent` function which took the entire state of the `World` as an argument, an event instance, and then returned a new state of the `World`:

```c#
    World HandleEvent(World world, Event event) => ...;
```
Now, we could fold over a series of events to have an entirely pure application:
```c#
    events.Fold(initialWorldState, HandleEvent);
```
This works, but it requires all global state to be in-memory, in a type called `World`.  This isn't practical for all but the simplest applications.  It certainly doesn't support a file-system, a 3rd-party database, etc.

To deal with the real-world _`World`_, we need to somehow capture _actions_ on the world as pure data, so that we can have a controlled _fold-like_ operation on the real-world.  

What is a pure data representation of side-effect?  The simplest is a lambda:

```c#
    static Func<Option<string[]>> readAllLines(string path) =>
        () => 
        {
            try
            {
                return File.ReadAllLines(path);
            }
            catch
            {
                return None;
            }
        };
```
The `Func<A>` is a data structure that captures the invocation, it captures the exception, and can be run on-demand.  So, if you collected a sequence of `Func` then you could force them to invoke in-sequence, or build in whatever constraints you need.  

## `Try<A>`

Instead of using `Func<A>` we could instead define a `delegate`:
```c#
    public delegate Fin<A> IO<A>();
```
Then update our `readAllLines` and add a `writeAllLines` function:
```c#
    static IO<string[]> readAllLines(string path) =>
        () => File.ReadAllLines(path);

    static IO<string> writeAllLines(string path, string[] lines) =>
        () => { File.WriteAllLines(path, lines); return unit; }
```
And some supporting functions:
```c#
    public static class IOExtensions
    {
        // Wrap up the error handling
        public Either<Error, A> Run<A>(this IO<A> ma)
        {
            try
            {
                 return ma();
            }
            catch(Exception e)
            {
                 return Error.New("IO error", e);
            }
        }

        public IO<B> Select<A, B>(this IO<A> ma, Func<A, B> f) => () =>
            f(ma());

        public IO<B> SelectMany<A, B>(this IO<A> ma, Func<A, IO<B>> f) => () =>
            f(ma())();

        public IO<C> SelectMany<A, B, C>(this IO<A> ma, Func<A, IO<B>> bind, Func<A, B, C> project) => 
            ma.SelectMany(a => bind(a).Select(b => project(a, b)));
    }
```
We can now compose our IO:
```c#
    var computation = from lines in readAllLines(inpath)
                      from _     in writeAllLines(outpath, lines)
                      select unit;
```
This gives us a pure data representation of the IO, we can then safely invoke it:
```c#
    Either<Error, Unit> result = computation.Run();
```
What have we gained?  
* The construction of `computation` is pure
* All side-effects are now encapsulated and run in a single function `Run`
* Exceptions are elegantly handled, returning a type that we can work with: `Either<Error, A>`

This is pretty good, we're some way along the journey of capturing side-effects.  For experienced users of this library `IO<A>` may be familiar to you in its behaviour: it's `Try<A>`.  

What can't we do?
* Abstract away from the IO calls themselves:
    * We can't inject mocked IO calls
    * Running the computation is a bit of a black box

## `Reader<Env, A>`

Let's try to solve the injection of mocked IO.  How would we do that?  Using a DI framework is not an option, we want to do this in a purely functional way.  If we extend the `IO<A>` type to have an _environment_, then we could thread the environment through the computation.  You could think of the _enviroment_ like the `World` type mentioned ealier:

```c#
    public delegate Either<Error, A> IO<Env, A>(Env env);
```
We've extended the IO `delegate` to have an additional parameter of `Env`.  It can be anything we want.  But importantly, we don't return an environment, and so it's fixed.  Let's change the implementation:

```c#
    public static class IOExtensions
    {
        // Wrap up the error handling
        public Either<Error, A> Run<Env, A>(this IO<Env, A> ma, Env env)
        {
            try
            {
                 return ma(env);
            }
            catch(Exception e)
            {
                 return Error.New("IO error", e);
            }
        }

        public IO<Env, B> Select<Env, A, B>(this IO<Env, A> ma, Func<A, B> f) => env =>
            f(ma(env));

        public IO<Env, B> SelectMany<Env, A, B>(this IO<Env, A> ma, Func<A, IO<Env, B>> f) => env =>
            f(ma(env))(env);

        public IO<Env, C> SelectMany<Env, A, B, C>(this IO<Env, A> ma, Func<A, IO<Env, B>> bind, Func<A, B, C> project) =>
            ma.SelectMany(a => bind(a).Select(b => project(a, b)));
    }
```
Then update our `readAllLines` and add a `writeAllLines` function:
```c#
    public interface FileIO
    {
        string[] ReadAllLines(string path);
        Unit WriteAllLines(string path, string[] lines);
    }

    static IO<Env, string[]> readAllLines<Env>(string path) 
        where Env : FileIO =>
            env => env.ReadAllLines(path);

    static IO<Env, string> writeAllLines<Env>(string path, string[] lines)
        where Env : FileIO =>
            env => env.WriteAllLines(path, lines);
```
We have now defined an interface called `FileIO` and added constraints to the `Env` that is passed to `readAllLines` and `writeAllLines`.  That means we can inject our own defintions of `readAllLines` and `writeAllLines`.  It also means we're declaring upfront (via the constraints) the expected IO operations in the function.

```c#

    public class LiveEnv : FileIO
    {
        public string[] ReadAllLines(string path) => File.ReadAllLines(path);
        public Unit WriteAllLines(string path, string[] lines) => { File.WriteAllLines(path, lines); return unit; }
    }

    // Create the application environment (we do this once at app startup)
    var appEnv = new LiveEnv();

    // Create the pure computation
    var computation = from lines in readAllLines<LiveEnv>(inpath)
                      from _     in writeAllLines<LiveEnv>(outpath, lines)
                      select unit;

    // Run the computation with the environment:
    Either<Error, Unit> result = computation.Run(appEnv);
```

What have we gained?  
* The construction of `computation` is pure
* All side-effects are now encapsulated and run in a single function `Run`
* Exceptions are elegantly handled, returning a type that we can work with: `Either<Error, A>`
* More declarative functions (constraints)
* We have completely abstracted away from the side-effecting operations
    * We can inject our own effects, which makes testing easier
* As well as injectable behaviours, we can use the `Env` to pass through configuration data, which also abstracts away from global configuration state.

We have captured some of the original `HandleEvent` example from the beginning of this document.  The main difference is we don't return a new `Env`, because we're modifying the real world.

This new definition of `IO<Env, A>` is the `Reader<Env, A>` from language-ext.  So think of the `Reader` as a way of threading a static world through the computation.

What haven't we gained?

* An opinionated way to build `Reader` environments, or any infrastructure around `Reader` to deal with common IO or the real-world async/sync mismatch.  

## `Aff` and `Eff` monad

I have lost count of how many times I've been asked about how to do IO in functional programming, as you can see above there are several approaches.  I figured it would be valuable for this library to have an _opinionated_ approach, with infrastructure built around those opinions.  This is where the `Aff` and `Eff` monads come in:

| Type | Behaviour |
| --- | --- |
|  `Eff<A>` | A synchronous effect - equivalent to `Try<A>` |
| `Aff<A>` | An asynchronous effect - equivalent to `TryAsync<A>` |
| `Eff<RT, A>` | A synchronous effect with an injectable _runtime_ environment - equivalent to `Reader<RT, A>` |
| `Aff<RT, A>` | An asynchronous effect with an injectable _runtime_ environment - no current equivalent |

These types have all been designed to work seamlessly with each other, and so can be combined in the same LINQ expression for example.  `Eff<A>` and `Aff<A>` are explicitly for capturing side-effects that don't need to reference an external environment.  `Eff<RT, A>` and `Aff<RT, A>` are there to allow external injection of 'global' configuration and behaviour, like `Reader`.

They have also been highly optimised to minimise allocations and to stop repeated lazy invocation (memoisation).  They're structs which reduces heap-allocation, and internally [the asynchronous types] use `ValueTask`, which again is a struct and is much more optimal than `Task`.

Finally, there are built-in wrappers for the existing IO behaviours in the .NET BCL.  With support for building an extensible _runtime_.

## Building a runtime

The key aspect of this opinionated approach is less about the monadic types themselves, and more about how we build a runtime environment for our application.  We use an ad-hoc polymorphic technique to make this work.  Let's define our `FileIO` from before.

```c#
    public interface FileIO
    {
        string[] ReadAllLines(string path);
        Unit WriteAllLines(string path, string[] lines);
    }
```
It's the same.  The difference is how this makes it into the runtime, we don't derive our runtime-type from `FileIO`, instead we create a _trait_ interface.  By convention we will prefix the trait interface name with `Has`, where we state the runtime 'Has file IO' for example:

```c#
    public interface HasFileIO<RT> 
        where RT : struct, HasFileIO<RT>
    {
        Eff<RT, FileIO> FileEff { get; }
    }
```
It is important to follow the constraint convention too.  We're saying the runtime must be a struct, and must be derived from `HasFileIO<RT>`

Now let's build a runtime:

```c#
    public struct LiveRuntime : HasFile<Runtime>
    {
        public Eff<RT, FileIO> FileEff => SuccessEff(LiveFileIO.Default);
    }
```

This is where the use of traits makes this a bit easier to manage.  Instead of including all of the functions of `FileIO` in our runtime, we have a single property that redirects to our live `FileIO` implementation.  Let's create it:

```c#
    public struct LiveFileIO : FileIO
    {
        public static readonly FileIO Default = new LiveFileIO();

        public string[] readAllLines(string path) =>
            File.ReadAllLines(path);

        public string writeAllLines(string path, string[] lines)
        {
            File.WriteAllLines(path, lines); 
            return unit; 
        }
    }
```
We could quite easily build a test version of these behaviours, and a `TestRuntime` for unit-testing.

How can we use those functions?
```c#
    // Define a runtime agnostic file copying function
    public static Eff<RT, Unit> CopyFile<RT>(string source, string dest) 
        where RT : struct, HasFile<RT> =>
            from lines in default(RT).FileEff.Map(rt => rt.ReadAllLines(source))
            from _     in default(RT).FileEff.Map(rt => rt.WriteAllLines(dest, lines))
            select unit;

    // Try it
    var result = CopyFile<LiveRuntime>(src, dest);
    result.RunIO(new LiveRuntime());
```
Urggh!  That's not an improvement, that `default(RT).FileEff.Map` nonsense is ugly and hard to read.  We're not declarative here.  So we wrap them in `static` functions
```c#
    public static class File<RT>
        where RT : struct, HasFile<RT>
    {
        public static string[] readAllLines(string path) =>
            default(RT).FileEff.Map(rt => rt.ReadAllLines(path));

        public static Unit writeAllLines(string path, string[] lines) =>
            default(RT).FileEff.Map(rt => rt.WriteAllLines(path, lines));
    }
```
Now we can write the `CopyFile` function like this:
```c#
    // Define a runtime agnostic file copying function
    public static Eff<RT, Unit> CopyFile<RT>(string source, string dest) 
        where RT : struct, HasFile<RT> =>
            from lines in File<RT>.readAllLines(source)
            from _     in File<RT>.writeAllLines(dest, lines)
            select unit;
```

> This may seem like a lot of effort to define the IO operations: building an interface, building a trait-interface, and building a static class to run them.  But we do this once for each type of IO we do.  We build our runtime behaviours once as well.  Once the IO behaviours are built, we just use them like we use `System.IO.File.ReadAllText`, it's baked in.  Luckily, a lot of this is built into language-ext, so you only need to build your own runtime and supplement with any bespoke IO you have.