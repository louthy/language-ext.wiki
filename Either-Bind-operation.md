I am trying to do something similar to the following Haskell code in languageext:

    Prelude> let isEven = \x -> if (x `mod` 2 == 0) then True else False
    Prelude> Right 3 >>= \x -> if isEven x then Right x else Left "Odd"
    Left "Odd"
    Prelude> Right 4 >>= \x -> if isEven x then Right x else Left "Odd"
    Right 4

I have created an `Either<Exception, IHttpResult>` type that I would like to do further (validation) transformations on in a series of `bind` operations.  However, I just can't seem to get the syntax correct for this.  In Haskell it is pretty easy.  Here is a simplified example of what I am trying to do:

    return Right<string, int>(1)
        .Map(i => i + 1)
        .Bind(i => { if (i % 2 == 0) Left<string, int>("Even"); else Right<string, int>(i); })
        .Map(v => v.ToString());

In Visual Studio the `i` in the lambda passed to `Bind` shows up as an int (which it should).  However, compilation fails with the `i % 2` as the compiler complains that the `i` is a `string` instead of an `int` which is what I would expect.

Any ideas how to make this work?

Edit:

Never mind.  I forgot the `return` keyword in the statement lambda.  I was thinking Haskell and writing C#.  I'm not sure why this would cause the compiler to mistake an `int` for a `string`, though.  The call to `Bind` is now:

    ...
    .Bind(i => { if (i % 2 == 0) return Left<string, int>("Even"); else return Right<string, int>(i); })
                                 ^^^^^^                                 ^^^^^^
    ...

