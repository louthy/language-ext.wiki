After that little digression on basic types, we can turn back to functions again, and in particular the puzzle we mentioned earlier: if a mathematical function can only have one parameter, then how is it possible that an C# function can have more than one?

This is done one of two ways:

1. By passing a tuple of arguments as a single parameter
2. A function with multiple parameters is rewritten as a series of new functions, each with only one parameter.  This is called "currying", after Haskell Curry, a mathematician who was an important influence on the development of functional programming.

To see how this works in practice, let’s use a very basic curried example that prints two numbers:
```c#
    static Func<int, Func<int, Unit>> printTwoParameters = x => y =>
    {
        Console.WriteLine($"x={x} y={y}");
        return unit;
    };
```
Let’s examine this in more detail:

1. Construct the _field_ called "printTwoParameters" which is a `Func` but with only one parameter: `int x` and that returns a `Func<int, Unit>`.
2. Inside that, construct a _sub-function_ that has only one parameter: `int y`. Note that this inner function uses the `x` parameter but `x` is not passed to it explicitly as a parameter. The `x` parameter is in scope, so the inner function can see it and use it without needing it to be passed in.
3. Finally, return the newly created subfunction.
4. This returned function is then later used against `y`. The `x` parameter is baked into it, so the returned function only needs the `y` param to finish off the function logic.

By rewriting it this way, the compiler has ensured that every function has only one parameter, as required. So when you use `printTwoParameters`, you might think that you are using a two parameter function, but it is actually only a one parameter function! You can see for yourself by passing only one argument instead of two:
```c#
    // eval with one argument
    Func<int, Unit> f = printTwoParameters(1);
```
If you evaluate it with one argument, you don't get an error, you get back a function.

So what you are really doing when you call `printTwoParameters` with two arguments is:

* You call `printTwoParameters` with the first argument `(x)`
* `printTwoParameters` returns a new function that has `x` baked into it.
* You then call the new function with the second argument (y)

Here is an example of the step by step version, and then the normal version again.

```c#
    // step by step version
    var x = 6;
    var y = 99;
    var intermediateFn = printTwoParameters(x); // return fn with 
                                                // x "baked in"

    var result  = intermediateFn(y); 

    // inline version of above
    var result  = printTwoParameters(x)(y);
```
As you can see from the inline version, the nasty side-effect of currying is that we end up writing our arguments list like so: `(x)(y)`, which is ugly in anybody's book.  And declaring it as:
```c#
   Func<int, Func<int, Unit>> f = x => y =>
```
is also burdensome as well as imparts a run-time cost.  

So we can declare `printTwoParameters` the 'classic way':

```c#
    static Unit PrintTwoParameters(int x, int y)
    {
        Console.WriteLine($"x={x} y={y}");
        return unit;
    }
```
And then call `curry` from `Prelude`:
```c#
    var printTwoParameters = curry(PrintTwoParameters);

    var x = 6;
    var y = 99;
    var intermediateFn = printTwoParameters(x); // return fn with 
                                                // x "baked in"

    var result  = intermediateFn(y); 

    // inline version of above
    var result  = printTwoParameters(x)(y);
```

## Functions with more than two parameters

How does currying work for functions with more than two parameters? Exactly the same way: for each parameter except the last one, the function returns an intermediate function with the previous parameters baked in.

Consider this contrived example. I have explicitly specified the types of the parameters, but the function itself does nothing.

let multiParamFn (p1:int)(p2:bool)(p3:string)(p4:float)=
   ()   //do nothing

let intermediateFn1 = multiParamFn 42    
   // intermediateFn1 takes a bool 
   // and returns a new function (string -> float -> unit)
let intermediateFn2 = intermediateFn1 false    
   // intermediateFn2 takes a string 
   // and returns a new function (float -> unit)
let intermediateFn3 = intermediateFn2 "hello"  
   // intermediateFn3 takes a float 
   // and returns a simple value (unit)
let finalResult = intermediateFn3 3.141
The signature of the overall function is:

val multiParamFn : int -> bool -> string -> float -> unit
and the signatures of the intermediate functions are:

val intermediateFn1 : (bool -> string -> float -> unit)
val intermediateFn2 : (string -> float -> unit)
val intermediateFn3 : (float -> unit)
val finalResult : unit = ()
A function signature can tell you how many parameters the function takes: just count the number of arrows outside of parentheses. If the function takes or returns other function parameters, there will be other arrows in parentheses, but these can be ignored. Here are some examples:

int->int->int      // two int parameters and returns an int

string->bool->int  // first param is a string, second is a bool,  
                   // returns an int

int->string->bool->unit // three params (int,string,bool) 
                        // returns nothing (unit)

(int->string)->int      // has only one parameter, a function
                        // value (from int to string)
                        // and returns a int

(int->string)->(int->bool) // takes a function (int to string) 
                           // returns a function (int to bool) 
Issues with multiple parameters
The logic behind currying can produce some unexpected results until you understand it. Remember that you will not get an error if you evaluate a function with fewer arguments than it is expecting. Instead you will get back a partially applied function. If you then go on to use this partially applied function in a context where you expect a value, you will get obscure error messages from the compiler.

Here's an innocuous looking function:

// create a function
let printHello() = printfn "hello"
What would you expect to happen when we call it as shown below? Will it print "hello" to the console? Try to guess before evaluating it, and here's a hint: be sure to take a look at the function signature.

// call it
printHello
It will not be called as expected. The original function expects a unit argument that was not supplied, so you are getting a partially applied function (in this case with no arguments).

How about this? Will it compile?

let addXY x y = 
    printfn "x=%i y=%i" x     
    x + y 
If you evaluate it, you will see that the compiler complains about the printfn line.

printfn "x=%i y=%i" x
//^^^^^^^^^^^^^^^^^^^^^
//warning FS0193: This expression is a function value, i.e. is missing
//arguments. Its type is  ^a -> unit.
If you didn't understand currying, this message would be very cryptic! All expressions that are evaluated standalone like this (i.e. not used as a return value or bound to something with "let") must evaluate to the unit value. And in this case, it is does not evaluate to the unit value, but instead evaluates to a function. This is a long winded way of saying that printfn is missing an argument.

A common case of errors like this is when interfacing with the .NET library. For example, the ReadLine method of a TextReader must take a unit parameter. It is often easy to forget this and leave off the parens, in which case you do not get a compiler error immediately, but only when you try to treat the result as a string.

let reader = new System.IO.StringReader("hello");

let line1 = reader.ReadLine        // wrong but compiler doesn't 
                                   // complain
printfn "The line is %s" line1     //compiler error here!
// ==> error FS0001: This expression was expected to have 
// type string but here has type unit -> string    

let line2 = reader.ReadLine()      //correct
printfn "The line is %s" line2     //no compiler error 
In the code above, line1 is just a pointer or delegate to the Readline method, not the string that we expected. The use of () in reader.ReadLine() actually executes the function.

Too many parameters
You can get similar cryptic messages when you have too many parameters as well. Here are some examples of passing too many parameters to printf.

printfn "hello" 42
// ==> error FS0001: This expression was expected to have 
//                   type 'a -> 'b but here has type unit    

printfn "hello %i" 42 43
// ==> Error FS0001: Type mismatch. Expecting a 'a -> 'b -> 'c    
//                   but given a 'a -> unit    

printfn "hello %i %i" 42 43 44
// ==> Error FS0001: Type mismatch. Expecting a 'a->'b->'c->'d    
//                   but given a 'a -> 'b -> unit   
For example, in the last case, the compiler is saying that it expects the format argument to have three parameters (the signature 'a -> 'b -> 'c -> 'd has three parameters) but it is given only two (the signature 'a -> 'b -> unit has two parameters).

In cases not using printf, passing too many parameters will often mean that you end up with a simple value that you then try to pass a parameter to. The compiler will complain that the simple value is not a function.

let add1 x = x + 1
let x = add1 2 3
// ==>   error FS0003: This value is not a function 
//                     and cannot be applied
If you break the call into a series of explicit intermediate functions, as we did earlier, you can see exactly what is going wrong.

let add1 x = x + 1
let intermediateFn = add1 2   //returns a simple value
let x = intermediateFn 3      //intermediateFn is not a function!
// ==>   error FS0003: This value is not a function 
//                     and cannot be applied
