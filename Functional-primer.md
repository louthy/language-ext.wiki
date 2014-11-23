## Introduction

If you've never done any functional programming before, or are new to it, then you may wonder what all the fuss is about.  Why would you want to bend C# in a way that goes against the idioms of the language?  'Why not just use F#?' is a common theme.  Well on the latter point, F# isn't always an option.  The project I work on is a 9 year old C# web-app which I can't just walk away from.  I have however had the chance to build F# satellite projects which (along with Haskell) have woken me up from an OO stupor.  I would like to take some of the functional concepts into C#, and that's why this library exists.  

The entire goal is to try and make more robust applications.  Applications that don't suffer from the same old problems.  The problems that happen so often that you've become accustomed to their existence and don't even realise the hell they're giving you any more.  A sort of Stockholm Syndrome for programmers.

[I saw a manifesto](http://simontcousins.azurewebsites.net/manifesto/) for improving the quality of code (for functional or imperative) which rings true from my experience:

* Functions and Types over classes
* Purity over mutability
* Composition over inheritance
* Higher-order functions over method dispatch
* Options over nulls

I would add one:

* Expressions over statements

So what is 'functional'?  Well, there's plenty of disagreement on what exactly makes something functional.  My guiding definition is this:

* __Everything is an expression__

The problem with C# is that it's fundamentally statement based (imperative), not expression based (functional).  You can imagine that C# is a list of instructions for the computer, whereas F# is a tree of instructions for the computer.  This is an oversimplification, but I hope you get my point.  There's a ton of interesting properties that come from the expression based approach that lead to more robust programs which are easier to refactor and build upon.  

I've been coding OO for probably 17 years (before that 12 years of procedural programming) and I can honestly say that, apart from generic libraries, code doesn't get re-used or composed.  That's because classes are too coarse a programming-unit to fully re-use or compose.  Functions are composable and re-usable and injectable, classes on the whole aren't without epic boilerplate.

Pure, expression based programming allows one to reason about the output for a particular input.  If `assert(foo(5) == 6)` is `true` in an imperative app, then it might not be `true` the next time you call it.  If `assert(foo(5) == 6)` is true in a pure expression, then it will always be true.  Surely that should be the goal?  To make all of our logic into pure expressions.  Not just for the goal of allowing us to write tests, but for the goal of making it easier for programmers to reason about the code they're writing.

## C# 6.0
With the release of C# 6.0 there are a number of features which dramatically enhance the experience of programming functionally.  For example.  A method is a pure expression when the first thing in its body is `return`:
```C#
    public int Add(int x, int y)
    {
        return x + y;
    }
```
Methods that are expressions can now be written thus:
```C#
    public int Add(int x, int y) => x + y;
```
The return is implicit and the scope is not required, removing a lot of the clutter, and making it easier to write expressions than classic statement based methods.

What about this?

```C#
    public int OneOrZero(bool x) => if( x ) return 1; else return 0;
```
Won't compile!  Why not?  Well, that's an `if` statement, not an `if` expression.  We've run into our first C# expression limitation: there will be more.  To do branching you need to use the [ternary operator](http://msdn.microsoft.com/en-us/library/ty67wk28.aspx):

```C#
    public int OneOrZero(bool x) => x ? 1 : 0;
```
That is now an expression.  Note there are important things to note about the ternary operator:

* It must return a value.  Let's call it `T`
* Both the true and false branch much return `T` and must be expressions.  So this is out:
```C#
    public int OneOrZero(bool x) => 
        x ? Console.WriteLine(x);
            return 1;
          : 0;
```
There are multiple statements on the true branch, so that won't compile.  `Console.WriteLine(x)` is a problem, because it returns `void`.  `void` isn't a real type and it's not a real value.  So you can't `return` a `void`.  

## Void and side-effects
So what does `void` really mean.  If you look at the bigger picture, a method that returns nothing must be doing _something_ right?  It has what's known as a side-effect.  In this case, writing something to the std-out buffer.  This is one of the areas where imperative programming can get us into a mess: uncontrollable side-effects.  It makes our code harder to test and harder to reason about.

Programs must have side-effects, otherwise they would be mostly useless.  So what do we do about it?  Well there's an advanced functional construct called a [monad](https://github.com/louthy/csharp-monad).  I won't get into that now, because it's far too early to go down that path.  To start off with my advice is this:  move the side-effects to the edges, and keep the inside as an expression, i.e.:

```C#
    string input = File.ReadText(path);
    string output = DoMyExpression(input);
    File.WriteText(path,output);
```

The key aspect of this is that an expression is a projection from an input value to an output value.  The output value is entirely dependent on the input and nothing else: it's mathematical, it's [referentially transparent](http://en.wikipedia.org/wiki/Referential_transparency_%28computer_science%29).  That makes the expression [pure](http://en.wikipedia.org/wiki/Pure_function).  So that means not using member values, global state, loading files, etc.  They should all be gathered before the expression, and passed through as inputs.

That means your function: `DoMyExpression()` is testable, reliably, 100% of the time - it can also be cached reliably.  The messy stuff outside of it is what you need to worry about, not the core logic within.

Sometimes, because of the limitations of C#, you will need to use statements within as well, but generally if your function's output is entirely dependent on its input then you're in a good place.

One final thing to mention with `void` is that it can't be assigned to anything.  So you can't have an expression where the right-hand side doesn't have a value.  So this library introduces the `Unit` type, which should be used as an alternative to `void`.  `Unit` is a type that can only have a single value, itself.  It has the same meaning as `void`, i.e. 'there's nothing to see here', but it has a value, which means it can be used in expressions.  

## Value|null|Exception

The problem then comes that C# methods don't just return a single value.  They can return up to three distinct 'types'

* The type you asked for (in the example above, it's `string`)
* `null` - which, even though it's got the type `string`, it doesn't honour the contract of the `String` class.
* `Exception` - yes, it's a return value.  Your method can exit by _not_ returning a `null` or a `string` and instead throwing an exception.  It's almost as bad as `goto` in its behaviour. 

That adds a massive amount of extra complexity.  The 'null problem' is huge, because it says it's actually a `string`; but when you try to use it as such, it will throw an exception.

That is one of the key reasons for this library to exist.  It's to stop methods from returning three possible types, and instead return one.  Your code is then forced to acknowledge the three possible outcomes before it can continue using them.

This is done using:

* `Option<T>` - It won't allow `null` to be returned.  
* `Either<R,L>` - Also won't allow `null` to be returned, but will allow second known type which represents a non-exceptional error
* `TryOption<T>` - This won't allow `null` to be returned, and will catch any thrown exception.  You must then deal with them before continuing.

By using these types you are again working with a single output for an input, and you can start to reason about your code, and properly test your code knowing there aren't any gotchas.

## Tuple
That leads nicely onto tuples.  In C# you create a tuple like this:

```C#
    Tuple.Create(first,last);
```
And consume it thus:
```C#
   Tuple<string,string> tup = GetFullName();
   var first = tup.Item1;
   var last = tup.Item2;
```
That's cumbersome, to the point where C# has another method of getting multiple values out of a method.  It's the dreaded `out` parameters.  They are awkward to use, and break the expression balance of lhs = rhs.  

This is another aspect that this library is trying to solve; and does so by first providing an easier way to generate tuples:
```C#
    var fullName = tuple(first,last);
```
And secondly allows you to use them in an expression by projecting the ItemX properties onto parameters in a lambda:
```C#
   var res = fullName.With( (first,last) => "\{first} \{last}" );
```

## Conclusion

This is only skimming the surface, check the detailed documentation on the other pages to see how this is all put into practice.  

You might start to see a running theme here.  It's all about controlling the returned value from methods so that we can create logic that depends on one type, not multiple types, or as in the case of `void`, no type.  

Once you have control over the return values then you instantly have a lot more general control over the behaviour of your code.  This foundation then empowers the rest of the functions in this library, which enables powerful expression based logic to be authored.

Paul Louth