Now that you know how to define functions, how can you organise them?  Classically in C# we use _methods_; and methods are attached to objects with state.  This is a pattern of behaviour that you'll want to start distancing yourself from as you start to think functionally.

## Modules

Modules is a term taken from F# (and OCaml, ...) which are basically organisational units for groups of functions.  In C# you can do this by using static classes with static methods and without any static state.

Why do you want to do this?  Your functions (static methods) if not working with instance state or static state are much more likely to be _pure_.  

TBC

