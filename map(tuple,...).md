#### Description

Function that projects a tuple's `ItemX` members onto the arguments of the `Func<..>` provided.

#### Namespace

`LanguageExt.Prelude`

#### Definitions

Function | Description
---------|------------
`map(tuple,Func<a,b,r> fn)` | Project tuple onto function with two arguments
`map(tuple,Func<a,b,c,r> fn)` | Project tuple onto function with three arguments
`map(tuple,Func<a,b,c,d,r> fn)` | Project tuple onto function with four arguments
`map(tuple,Func<a,b,c,d,e,r> fn)` | Project tuple onto function with five arguments
`map(tuple,Func<a,b,c,d,e,f,r> fn)` | Project tuple onto function with six arguments
`map(tuple,Func<a,b,c,d,e,f,g,r> fn)` | Project tuple onto function with seven arguments

#### Example

```C#
    var name = tuple("Paul","Louth");
    var res = map( name, (first, last) => "\{first} \{last}" );
```

#### Remarks

There is a fluent variant:

```C#
    var name = tuple("Paul","Louth");
    var res = name.Map( (first, last) => "\{first} \{last}" );
```