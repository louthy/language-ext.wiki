Now that you know how to define functions, how can you organise them?  Classically in C# we use _methods_; and methods are attached to objects with state.  This is a pattern of behaviour that you'll want to start distancing yourself from as you start to think functionally.

## Modules

A module is just a set of functions that are grouped together, typically because they work on the same data type or types. 
 Modules is a term taken from F# (and OCaml, ...) which are basically organisational units for groups of functions.  In C# you can do this by using static classes with static methods and without any static state.

Here's a module that contains two functions:
```c#
public static class MathStuff
{
    static public int Add(int x, int y) =>
        x + y;

    static public int Subtract(int x, int y) =>
        x - y;
}
```
If you're a seasoned OO-head then you might be screaming "That's the [anaemic domain module](https://martinfowler.com/bliki/AnemicDomainModel.html)!".  All I can say to that is: Forget everything the Gang of Four have told you.  They are wrong.  Martin Fowler isn't some kind of god.  Well, he might be god of OO land, but he's responsible for many, many lost hours.  

The 'anaemic domain module' is a good thing, if:

* You work mostly with immutable types
* Your functions are mostly pure / referentially transparent (more on that later)

TBC