## Code-gen setup

To use the code-generation features of language-ext (which are totally optional by the way), then you must include the [LanguageExt.CodeGen](https://www.nuget.org/packages/LanguageExt.CodeGen) package into your project.  

To make the reference **build and design time only** (i.e. your project doesn't gain an additional dependencies because of the code-generator), open up your `csproj` and set the `PrivateAssets` attribute to `all`:
```xml
<ItemGroup>
  <PackageReference Include="LanguageExt.CodeGen" Version="3.3.4" PrivateAssets="all" />
  <PackageReference Include="CodeGeneration.Roslyn.BuildTime" Version="0.6.1" PrivateAssets="all" />
  <DotNetCliToolReference Include="dotnet-codegen" Version="0.6.1" />
</ItemGroup>
```

> Obviously, update the `Version` attributes to the appropriate values.  Also note that you will probably need the latest VS2019+ for this to work.  Even early versions of VS2019 seem to have problems.

## Record / product-types

_TBC: Create records from simple fields or property lists_

**Example 1**

```c#
    [Record]
    public partial struct Person
    {
        public readonly string Forename;
        public readonly string Surname;
    }
```

## Discriminated union / sum-types

_TBC: Create discriminated unions from an interface_

**Example 1**

```c#
    [Union]
    public interface Shape
    {
        Shape Rectangle(float width, float length);
        Shape Circle(float radius);
        Shape Prism(float width, float height);
    }
```

**Example 2**

```c#
    [Union]
    public interface Maybe<A>
    {
        Maybe<A> Just(A value);
        Maybe<A> Nothing();
    }
```
## Reader monad

_TBC: Auto-generation of a Reader monad that has a fixed environment_

**Example 1**

```c#
    [Reader(Env: typeof(IO))]
    public partial struct Subsystem<A>
    {
    }
```

## RWS monad

_TBC: Reader/Writer/State monad generator_

**Example 1**

```c#
    [RWS(WriterMonoid: typeof(MSeq<string>), 
         Env:          typeof(IO), 
         State:        typeof(Person), 
         Constructor:  "Pure", 
         Fail:         "Error" )]
    public partial struct Subsys<T>
    {
    }
```

## Immutable type transformation 

### `[With]`

_TBC: Auto-generation of `With` method within the type annotated, allows for easy provision of self-built immutable types_

### `[WithLens]`

_TBC: Auto-generation of `With` method _and_ lenses within the type annotated, allows for easy provision of self-built immutable types_

