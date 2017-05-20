LINQ (the grammar, not the fluent `IEnumerable` library) is an enormously powerful feature of C#.  It allows for very succinct processing of collections and data-sources from many sources.  But it has a much more fundamental property: it is C#'s way of _doing monads_.

Monad as a term is almost as famous for its mystique as it is in functional programming circles as a super-powered compositional tool.

## Why should I care about monads?

Because [a monad is a monoid in the category of endofunctors, so what's the problem?](http://james-iry.blogspot.co.uk/2009/05/brief-incomplete-and-mostly-wrong.html).  Only kidding.  This is a bit of a joke on the way that category theorists tend to describe monads.  And it's true their origins are from category theory, but then, so is polymorphism, and type theory, and actually all of programming.  So let's not get to caught up on that.

What are monads for?  Succinctly they're design patterns that allow you to stop writing the same error prone boilerplate over and over again.

`IEnumerable<A>` is a monad it removes the need to write:

```c#
    foreach(var a in listA)
    {
        foreach(var b in listB)
        {
             yield return Process(a, b);
        }
    }
```
Instead you can write:
```c#
    var result = from a in listA
                 from b in listB
                 select Process(a, b);
```
Now that might seem like a small win.  But for us functional programmers it's quite large, because the second example is an expression, whereas the first one isn't.  

OK, let's quickly go through some other monads to see how it removes boilerplate:
```c#
   using static LanguageExt.Prelude;

   Option<string> optionA = Some("Hello, ");
   Option<string> optionB = Some("World");
   Option<string> optionNone = None;

   var result1 = from x in optionA
                 from y in optionB
                 select x + y;

   var result2 = from x in optionA
                 from y in optionB
                 from z in optionNone
                 select x + y + z;
```
The `Option` monad represents optional values, they can be in one of two states: `Some(value)` or `None`.  In `result1` the output is `Some("Hello, World")`, in `result2` the output is `None`.  Whenever a `None` appears in the LINQ expression the final result will always be `None`.

This is the shortcut for `if`.  And it's an expression, which is good.  The imperative equivalent would be:
```c#
    string valueA = "Hello, ";
    string valueB = "Hello, ";
    string valueNone = null;

    string result1 = null;
    if(valueA != null)
    {
        if(valueB != null)
        {
           result1 = valueA + valueB; 
        }
    }

    string result2 = null;
    if(valueA != null)
    {
        if(valueB != null)
        {
            if(valueC != null)
            {
               result2 = valueA + valueB + valueC; 
            }
        }
    }
```
You may think "So what?" I could just change it to: `if(valueA != null && valueB != null && valueC != null)` to make it more concise.  And yes, in this trivial example you could.  But just imagine a real world example where `valueA`, `valueB`, `valueC` are calls to functions that depend on the previous values and you'll see that there is a complexity to this.  In fact it has a name: [Cyclomatic Complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity); and this is what we're reducing with the `Option` monad.

Writing with expressions also removes silly mistakes.  In fact whilst I was writing this I had written `result1 = valueA + valueB + valueC;` for the second example.  That mistake couldn't happen with the first one. 

And what about `else`?  Should we have done something there?  There is no compilation error, but a programmer looking at your code might not immediately know that there's a bug because you left off the `else` part of the statement.  This is a major source of bugs in C#.  So if you want to know why monads are useful, this is one reason right here.

TBC