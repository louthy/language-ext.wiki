In C# we have exactly one (sanctioned) way of handling errors: _exceptions_. Unfortunately exceptions are not declarative - that is, they don't appear in the function or method type-signatures.  

In _pure Functional Programming_ (pFP) we expect functions to be _pure_.  Pure functions have no side-effects, or indeed any effects at all other than mapping the input arguments and free variables to an output value.  That is, for all values in the domain of a function there should be a value in the co-domain.  And, in the process, we should leave no trace on the world or have depended on any global state.

What we gain from imposing these pFP constraints on ourselves is genuine, leak-free, composition. If we compose two pure functions into a new function; that resulting function will also be pure.  This is the pFP super power.

So, when we see function signatures like the ones below:

```c#
int ParseInt(string text)
```

We know that something else must be going on.  It is clearly possible to construct a `string` that can't be parsed into an `int`.  And therefore the signature is hiding something.  It is not declarative.





