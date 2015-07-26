## LanguageExt.Core ##

# T:LanguageExt.ActionObservable`1

 Executes an action post-subscription. This is useful when the action is going to publish to the observable. A kind of request/response. Use the IObservable extension method: PostSubscribeAction 



---
##### M:LanguageExt.ObservableExt.PostSubscribeAction``1(System.IObservable{``0},System.Action)

 Executes an action post-subscription. This is useful when the action is going to publish to the observable. A kind of request/response. 



---
##### M:LanguageExt.ObservableExt.PostSubscribeAction``1(System.IObservable{``0},System.Func{LanguageExt.Unit})

 Executes an action post-subscription. This is useful when the action is going to publish to the observable. A kind of request/response. 



---
# T:LanguageExt.Prelude

 DEPRECATED These items are still in the prelude but are now obsolete 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 

 Usage: Add 'using LanguageExt.Prelude' to your code. 



---
##### M:LanguageExt.Prelude.curry``3(System.Func{``0,``1,``2})

 Curry the function 'f' provided. You can then partially apply by calling: var curried = curry(f); var r = curried(a)(b) 



---
##### M:LanguageExt.Prelude.curry``4(System.Func{``0,``1,``2,``3})

 Curry the function 'f' provided. You can then partially apply by calling: var curried = curry(f); var r = curried(a)(b)(c) 



---
##### M:LanguageExt.Prelude.curry``5(System.Func{``0,``1,``2,``3,``4})

 Curry the function 'f' provided. You can then partially apply by calling: var curried = curry(f); var r = curried(a)(b)(c)(d) 



---
##### M:LanguageExt.Prelude.curry``6(System.Func{``0,``1,``2,``3,``4,``5})

 Curry the function 'f' provided. You can then partially apply by calling: var curried = curry(f); var r = curried(a)(b)(c)(d)(e) 



---
##### M:LanguageExt.Prelude.curry``7(System.Func{``0,``1,``2,``3,``4,``5,``6})

 Curry the function 'func' provided. You can then partially apply by calling: var curried = curry(f); var r = curried(a)(b)(c)(d)(e)(f) 



---
##### M:LanguageExt.Prelude.curry``8(System.Func{``0,``1,``2,``3,``4,``5,``6,``7})

 Curry the function 'func' provided. You can then partially apply by calling: var curried = curry(f); var r = curried(a)(b)(c)(d)(e)(f)(g) 



---
##### M:LanguageExt.Prelude.curry``9(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8})

 Curry the function 'func' provided. You can then partially apply by calling: var curried = curry(f); var r = curried(a)(b)(c)(d)(e)(f)(g)(h) 



---
##### M:LanguageExt.Prelude.curry``10(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9})

 Curry the function 'func' provided. You can then partially apply by calling: var curried = curry(f); var r = curried(a)(b)(c)(d)(e)(f)(g)(h)(i) 



---
##### M:LanguageExt.Prelude.curry``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10})

 Curry the function 'func' provided. You can then partially apply by calling: var curried = curry(f); var r = curried(a)(b)(c)(d)(e)(f)(g)(h)(i)(j) 



---
##### M:LanguageExt.Prelude.Rws``4(``3)

 Reader Writer State monad constructor 

Returns: Rws monad



---
##### M:LanguageExt.Prelude.tell``3(``1)

 RWS monad 'tell' Adds an item to the writer's output 

Returns: Rws monad



---
##### M:LanguageExt.Prelude.ask``3

 RWS monad 'ask' Gets the 'environment' so it can be used 

Returns: Rws monad with the environment in as the wrapped value



---
##### M:LanguageExt.Prelude.ask``4(System.Func{``0,``3})

 RWS monad 'ask' Gets the 'environment' and maps it 

Returns: Rws monad with the mapped environment in as the wrapped value



---
##### M:LanguageExt.Prelude.get``3

 Get the state from monad into its wrapped value (RWS) 

Returns: Rws monad with state in the value



---
##### M:LanguageExt.Prelude.put``3(``2)

 Set the state (RWS) 

Returns: Rws monad with state set and with a Unit value



---
##### M:LanguageExt.Prelude.Writer``2(``1)

 Writer monad constructor 

|Name | Description |
|-----|------|
|value: |Wrapped value|
Returns: Writer monad



---
##### M:LanguageExt.Prelude.Writer``2(``1,System.Collections.Generic.IEnumerable{``0})

 Writer monad constructor 

|Name | Description |
|-----|------|
|value: |Wrapped value|
|Name | Description |
|-----|------|
|ws: |Writer log|
Returns: Writer monad



---
##### M:LanguageExt.Prelude.tell``1(``0)

 Writer monad 'tell' Adds an item to the writer's output 

|Name | Description |
|-----|------|
|value: ||
Returns: Writer monad



---
##### M:LanguageExt.Prelude.Reader``2(``1)

 Reader monad constructor 

|Name | Description |
|-----|------|
|value: |Wrapped value|
Returns: Reader monad



---
##### M:LanguageExt.Prelude.ask``1

 Reader monad 'ask' Gets the 'environment' so it can be used 

Returns: Reader monad with the environment in as the wrapped value



---
##### M:LanguageExt.Prelude.asks``2(System.Func{``0,``1})

 Reader monad 'ask' Gets the 'environment' and maps it 

Returns: Reader monad with the mapped environment in as the wrapped value



---
##### M:LanguageExt.Prelude.local``3(System.Func{``2,``0},LanguageExt.Reader{``0,``1})

 Executes a computation in a modified environment 

|Name | Description |
|-----|------|
|f: |The function to modify the environment.|
|Name | Description |
|-----|------|
|m: |Reader to modify|
Returns: Modified reader



---
##### M:LanguageExt.Prelude.local``2(System.Func{``0,``0},LanguageExt.Reader{``0,``1})

 Executes a computation in a modified environment 

|Name | Description |
|-----|------|
|f: |The function to modify the environment.|
|Name | Description |
|-----|------|
|m: |Reader to modify|
Returns: Modified reader



---
##### M:LanguageExt.Prelude.State``2(``1)

 State monad constructor 

|Name | Description |
|-----|------|
|value: |Value|
Returns: State monad



---
##### M:LanguageExt.Prelude.get``1

 Get the state from monad into its wrapped value 

Returns: State monad with state in the value



---
##### M:LanguageExt.Prelude.put``1(``0)

 Set the state 

Returns: State monad with state set and with a Unit value



---
##### M:LanguageExt.Prelude.query``1(``0[])

 Create a queryable 



---
##### M:LanguageExt.Prelude.map``2

 Create an immutable map 



---
##### M:LanguageExt.Prelude.map``2(System.Tuple{``0,``1}[])

 Create an immutable map 



---
##### M:LanguageExt.Prelude.map``2(System.Collections.Generic.KeyValuePair{``0,``1}[])

 Create an immutable map 



---
##### M:LanguageExt.Prelude.list``1

 Create an immutable list 



---
##### M:LanguageExt.Prelude.list``1(``0[])

 Create an immutable list 



---
##### M:LanguageExt.Prelude.array``1

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.array``1(``0)

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.array``1(``0[])

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.set``1

 Create an immutable set 



---
##### M:LanguageExt.Prelude.set``1(``0)

 Create an immutable set 



---
##### M:LanguageExt.Prelude.set``1(``0[])

 Create an immutable set 



---
##### M:LanguageExt.Prelude.stack``1

 Create an immutable stack 



---
##### M:LanguageExt.Prelude.stack``1(``0)

 Create an immutable stack 



---
##### M:LanguageExt.Prelude.cons``1(``0,System.Collections.Generic.IEnumerable{``0})

 Construct a list from head and tail head becomes the first item in the list Is lazy 



---
##### M:LanguageExt.Prelude.cons``1(``0,LanguageExt.Lst{``0})

 Construct a list from head and tail 



---
##### M:LanguageExt.Prelude.range(System.Char,System.Char)

 Lazily generate a range of chars. Remarks: Can go in a positive direction ('a'..'z') as well as negative ('z'..'a') 



---
##### M:LanguageExt.Prelude.range(LanguageExt.IntegerRange[])

 Lazily generate integers from any number of provided ranges 



---
##### M:LanguageExt.Prelude.range(LanguageExt.CharRange[])

 Lazily generate chars from any number of provided ranges 



---
##### M:LanguageExt.Prelude.with``2(``0,System.Func{``0,``1})

 Projects a value into a lambda Useful when one needs to declare a local variable which breaks your expression. This allows you to keep the expression going. 



---
##### M:LanguageExt.Prelude.with``3(``0,``1,System.Func{``0,``1,``2})

 Projects values into a lambda Useful when one needs to declare a local variable which breaks your expression. This allows you to keep the expression going. 



---
##### M:LanguageExt.Prelude.with``4(``0,``1,``2,System.Func{``0,``1,``2,``3})

 Projects values into a lambda Useful when one needs to declare a local variable which breaks your expression. This allows you to keep the expression going. 



---
##### M:LanguageExt.Prelude.par``3(System.Func{``0,``1,``2},``0)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``4(System.Func{``0,``1,``2,``3},``0,``1)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``4(System.Func{``0,``1,``2,``3},``0)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``5(System.Func{``0,``1,``2,``3,``4},``0,``1,``2)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``5(System.Func{``0,``1,``2,``3,``4},``0,``1)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``5(System.Func{``0,``1,``2,``3,``4},``0)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``6(System.Func{``0,``1,``2,``3,``4,``5},``0,``1,``2,``3)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``6(System.Func{``0,``1,``2,``3,``4,``5},``0,``1,``2)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``6(System.Func{``0,``1,``2,``3,``4,``5},``0,``1)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``6(System.Func{``0,``1,``2,``3,``4,``5},``0)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``7(System.Func{``0,``1,``2,``3,``4,``5,``6},``0,``1,``2,``3,``4)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``7(System.Func{``0,``1,``2,``3,``4,``5,``6},``0,``1,``2,``3)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``7(System.Func{``0,``1,``2,``3,``4,``5,``6},``0,``1,``2)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``7(System.Func{``0,``1,``2,``3,``4,``5,``6},``0,``1)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``7(System.Func{``0,``1,``2,``3,``4,``5,``6},``0)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``8(System.Func{``0,``1,``2,``3,``4,``5,``6,``7},``0,``1,``2,``3,``4,``5)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``8(System.Func{``0,``1,``2,``3,``4,``5,``6,``7},``0,``1,``2,``3,``4)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``8(System.Func{``0,``1,``2,``3,``4,``5,``6,``7},``0,``1,``2,``3)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``8(System.Func{``0,``1,``2,``3,``4,``5,``6,``7},``0,``1,``2)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``8(System.Func{``0,``1,``2,``3,``4,``5,``6,``7},``0,``1)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``8(System.Func{``0,``1,``2,``3,``4,``5,``6,``7},``0)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``9(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8},``0)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``9(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8},``0,``1)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``9(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8},``0,``1,``2)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``9(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8},``0,``1,``2,``3)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``9(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8},``0,``1,``2,``3,``4)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``9(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8},``0,``1,``2,``3,``4,``5)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``9(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8},``0,``1,``2,``3,``4,``5,``6)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``10(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9},``0)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``10(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9},``0,``1)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``10(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9},``0,``1,``2)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``10(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9},``0,``1,``2,``3)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``10(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9},``0,``1,``2,``3,``4)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``10(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9},``0,``1,``2,``3,``4,``5)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``10(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9},``0,``1,``2,``3,``4,``5,``6)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``10(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9},``0,``1,``2,``3,``4,``5,``6,``7)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10},``0)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10},``0,``1)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10},``0,``1,``2)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10},``0,``1,``2,``3)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10},``0,``1,``2,``3,``4)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10},``0,``1,``2,``3,``4,``5)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10},``0,``1,``2,``3,``4,``5,``6)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10},``0,``1,``2,``3,``4,``5,``6,``7)

 Partially apply 



---
##### M:LanguageExt.Prelude.par``11(System.Func{``0,``1,``2,``3,``4,``5,``6,``7,``8,``9,``10},``0,``1,``2,``3,``4,``5,``6,``7,``8)

 Partially apply 



---
##### M:LanguageExt.Prelude.delay(System.Action,System.TimeSpan)

 Execute an action after a specified delay 

|Name | Description |
|-----|------|
|f: |Action to execute|
|Name | Description |
|-----|------|
|delayFor: |Time span to delay for|


---
##### M:LanguageExt.Prelude.delay(System.Action,System.DateTime)

 Execute a function at a specific time 



> This will fail to be accurate across a Daylight Saving Time boundary 

|Name | Description |
|-----|------|
|f: |Action to execute|
|Name | Description |
|-----|------|
|delayUntil: |DateTime to wake up at.|


---
##### M:LanguageExt.Prelude.Cons``1(``0,System.Collections.Generic.IEnumerable{``0})

 Construct a list from head and tail head becomes the first item in the list Is lazy 



---
##### M:LanguageExt.Prelude.Cons``1(``0,LanguageExt.Lst{``0})

 Construct a list from head and tail 



---
##### M:LanguageExt.Prelude.Range(System.Int32,System.Int32,System.Int32)

 Lazily generate a range of integers. 



---
##### M:LanguageExt.Prelude.Range(System.Char,System.Char)

 Lazily generate a range of chars. Remarks: Can go in a positive direction ('a'..'z') as well as negative ('z'..'a') 



---
##### M:LanguageExt.Prelude.Range(LanguageExt.IntegerRange[])

 Lazily generate integers from any number of provided ranges 



---
##### M:LanguageExt.Prelude.Range(LanguageExt.CharRange[])

 Lazily generate chars from any number of provided ranges 



---
##### M:LanguageExt.Prelude.init``1(System.Int32,System.Func{System.Int32,``0})

 Generates a sequence of T using the provided delegate to initialise each item. 



---
##### M:LanguageExt.Prelude.initInfinite``1(System.Func{System.Int32,``0})

 Generates an infinite sequence of T using the provided delegate to initialise each item. Remarks: Not truly infinite, will end at Int32.MaxValue 



---
##### M:LanguageExt.Prelude.repeat``1(``0,System.Int32)

 Generates a sequence that contains one repeated value. 



---
##### M:LanguageExt.Prelude.Map``2

 Create an immutable map 



---
##### M:LanguageExt.Prelude.Map``2(System.Tuple{``0,``1}[])

 Create an immutable map 



---
##### M:LanguageExt.Prelude.Map``2(System.Collections.Generic.KeyValuePair{``0,``1}[])

 Create an immutable map 



---
##### M:LanguageExt.Prelude.List``1

 Create an immutable list 



---
##### M:LanguageExt.Prelude.List``1(``0[])

 Create an immutable list 



---
##### M:LanguageExt.Prelude.toList``1(System.Collections.Generic.IEnumerable{``0})

 Create an immutable list 



---
##### M:LanguageExt.Prelude.Array``1

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.Array``1(``0)

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.Array``1(``0[])

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.toArray``1(System.Collections.Generic.IEnumerable{``0})

 Create an immutable array 



---
##### M:LanguageExt.Prelude.Queue``1

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.Queue``1(``0)

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.Queue``1(``0[])

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.toQueue``1(System.Collections.Generic.IEnumerable{``0})

 Create an immutable queue 



---
##### M:LanguageExt.Prelude.Stack``1

 Create an immutable stack 



---
##### M:LanguageExt.Prelude.Stack``1(``0)

 Create an immutable stack 



---
##### M:LanguageExt.Prelude.Stack``1(``0[])

 Create an immutable stack 



---
##### M:LanguageExt.Prelude.toStack``1(System.Collections.Generic.IEnumerable{``0})

 Create an immutable stack 



---
##### M:LanguageExt.Prelude.Set``1

 Create an immutable set 



---
##### M:LanguageExt.Prelude.Set``1(``0)

 Create an immutable set 



---
##### M:LanguageExt.Prelude.Set``1(``0[])

 Create an immutable set 



---
##### M:LanguageExt.Prelude.toSet``1(System.Collections.Generic.IEnumerable{``0})

 Create an immutable set 



---
##### M:LanguageExt.Prelude.Query``1(``0[])

 Create a queryable 



---
##### M:LanguageExt.Prelude.toQuery``1(System.Collections.Generic.IEnumerable{``0})

 Convert to queryable 



---
##### M:LanguageExt.Prelude.match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching 



---
##### M:LanguageExt.Prelude.match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching 



---
##### M:LanguageExt.Prelude.match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching 



---
##### M:LanguageExt.Prelude.match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching 



---
##### M:LanguageExt.Prelude.match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching 



---
##### M:LanguageExt.Prelude.match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching 



---
##### M:LanguageExt.Prelude.match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching 



---
##### M:LanguageExt.Prelude.Optional``1(``0)

 Create an Option 

|Name | Description |
|-----|------|
|value: |Non-null value to be made optional|
Returns: If the value is null it will be None else Some(value)



---
##### M:LanguageExt.Prelude.Optional``1(System.Nullable{``0})

 Create an Option 

|Name | Description |
|-----|------|
|value: |Non-null value to be made optional|
Returns: If the value is null it will be None else Some(value)



---
##### M:LanguageExt.Prelude.map``2(``0,System.Func{``0,``1})

 Projects a value into a lambda Useful when one needs to declare a local variable which breaks your expression. This allows you to keep the expression going. 



---
##### M:LanguageExt.Prelude.map``3(``0,``1,System.Func{``0,``1,``2})

 Projects values into a lambda Useful when one needs to declare a local variable which breaks your expression. This allows you to keep the expression going. 



---
##### M:LanguageExt.Prelude.map``4(``0,``1,``2,System.Func{``0,``1,``2,``3})

 Projects values into a lambda Useful when one needs to declare a local variable which breaks your expression. This allows you to keep the expression going. 



---
##### M:LanguageExt.Prelude.map``5(``0,``1,``2,``3,System.Func{``0,``1,``2,``3,``4})

 Projects values into a lambda Useful when one needs to declare a local variable which breaks your expression. This allows you to keep the expression going. 



---
##### M:LanguageExt.Prelude.map``6(``0,``1,``2,``3,``4,System.Func{``0,``1,``2,``3,``4,``5})

 Projects values into a lambda Useful when one needs to declare a local variable which breaks your expression. This allows you to keep the expression going. 



---
##### M:LanguageExt.Prelude.identity``1(``0)

 Identity function 



---
##### M:LanguageExt.Prelude.failwith(System.String)

 Raises a lazy Exception with the message provided 

|Name | Description |
|-----|------|
|message: |Exception message|
Returns: Action that when executed throws



---
##### M:LanguageExt.Prelude.failwith``1(System.String)

 Raises an Exception wigth the messge provided 

|Name | Description |
|-----|------|
|message: |Exception message|
Returns: Throws an exception



---
##### M:LanguageExt.Prelude.raise``1(System.Exception)

 Raise an exception 

|Name | Description |
|-----|------|
|ex: |Exception to throw|
Returns: Throws an exception



---
##### M:LanguageExt.Prelude.exceptionIs``1(System.Exception)

 Identifies an exception as being of type E 

|Name | Description |
|-----|------|
|e: |Exception to test|
Returns: True if e is of type E



---
##### M:LanguageExt.EitherUnsafe`2.IfLeftUnsafe(System.Func{`1})

 Matches on Left only. Therefore Right is an identity function. 



---
##### M:LanguageExt.EitherUnsafe`2.IfLeftUnsafe(`1)

 Matches on Left only. Therefore Right is an identity function. 



---
##### M:LanguageExt.EitherUnsafe`2.IfRightUnsafe(System.Action{`1})

 Invokes the rightHandler if EitherUnsafe is in the Right state, otherwise nothing happens. 



---
# T:LanguageExt.ExceptionMatch`1

 Pattern matching for exceptions. This is to aid expression based error handling. 



---
##### M:LanguageExt.Map.clear``2(LanguageExt.Map{``0,``1})

 Clears all items from the map 

|Name | Description |
|-----|------|
|map: |Map to clear|


>Functionally equivalent to calling Map.empty as the original structure is untouched

Returns: Empty map



---
##### M:LanguageExt.Map.empty``2

 Creates a new empty Map 



---
##### M:LanguageExt.Map.create``2(System.Tuple{``0,``1}[])

 Creates a new Map seeded with the keyValues provided 



---
##### M:LanguageExt.Map.createRange``2(System.Collections.Generic.IEnumerable{System.Tuple{``0,``1}})

 Creates a new Map seeded with the keyValues provided 



---
##### M:LanguageExt.Map.add``2(LanguageExt.Map{``0,``1},``0,``1)

 Atomically adds a new item to the map 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if the key already exists

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map.tryAdd``2(LanguageExt.Map{``0,``1},``0,``1)

 Atomically adds a new item to the map. If the key already exists, then the new item is ignored 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map.tryAdd``2(LanguageExt.Map{``0,``1},``0,``1,System.Func{LanguageExt.Map{``0,``1},``1,LanguageExt.Map{``0,``1}})

 Atomically adds a new item to the map. If the key already exists then the Fail handler is called with the unaltered map and the value already set for the key, it expects a new map returned. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
|Name | Description |
|-----|------|
|Fail: |Delegate to handle failure, you're given the unaltered map and the value already set for the key|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map.addOrUpdate``2(LanguageExt.Map{``0,``1},``0,``1)

 Atomically adds a new item to the map. If the key already exists, the new item replaces it. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map.addOrUpdate``2(LanguageExt.Map{``0,``1},``0,System.Func{``1,``1},System.Func{``1})

 Retrieve a value from the map by key, map it to a new value, put it back. If it doesn't exist, add a new one based on None result. 

|Name | Description |
|-----|------|
|key: |Key to find|
[[T:System.Exception|T:System.Exception]]: Throws Exception if None returns null

[[T:System.Exception|T:System.Exception]]: Throws Exception if Some returns null

Returns: New map with the mapped value



---
##### M:LanguageExt.Map.addOrUpdate``2(LanguageExt.Map{``0,``1},``0,System.Func{``1,``1},``1)

 Retrieve a value from the map by key, map it to a new value, put it back. If it doesn't exist, add a new one based on None result. 

|Name | Description |
|-----|------|
|key: |Key to find|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException if None is null

[[T:System.Exception|T:System.Exception]]: Throws Exception if Some returns null

Returns: New map with the mapped value



---
##### M:LanguageExt.Map.addRange``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Tuple{``0,``1}})

 Atomically adds a range of items to the map. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of tuples to add|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if any of the keys already exist

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map.addRange``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{``0,``1}})

 Atomically adds a range of items to the map. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of tuples to add|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if any of the keys already exist

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map.tryAddRange``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Tuple{``0,``1}})

 Atomically adds a range of items to the map. If any of the keys exist already then they're ignored. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of tuples to add|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map.tryAddRange``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{``0,``1}})

 Atomically adds a range of items to the map. If any of the keys exist already then they're ignored. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of KeyValuePairs to add|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map.addOrUpdateRange``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Tuple{``0,``1}})

 Atomically adds a range of items to the map. If any of the keys exist already then they're replaced. 

|Name | Description |
|-----|------|
|range: |Range of tuples to add|
Returns: New Map with the items added



---
##### M:LanguageExt.Map.addOrUpdateRange``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{``0,``1}})

 Atomically adds a range of items to the map. If any of the keys exist already then they're replaced. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of KeyValuePairs to add|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map.remove``2(LanguageExt.Map{``0,``1},``0)

 Atomically removes an item from the map If the key doesn't exists, the request is ignored. 

|Name | Description |
|-----|------|
|key: |Key|
Returns: New map with the item removed



---
##### M:LanguageExt.Map.containsKey``2(LanguageExt.Map{``0,``1},``0)

 Checks for existence of a key in the map 

|Name | Description |
|-----|------|
|key: |Key to check|
Returns: True if an item with the key supplied is in the map



---
##### M:LanguageExt.Map.contains``2(LanguageExt.Map{``0,``1},System.Collections.Generic.KeyValuePair{``0,``1})

 Checks for existence of a key in the map 

|Name | Description |
|-----|------|
|key: |Key to check|
Returns: True if an item with the key supplied is in the map



---
##### M:LanguageExt.Map.contains``2(LanguageExt.Map{``0,``1},System.Tuple{``0,``1})

 Checks for existence of a key in the map 

|Name | Description |
|-----|------|
|key: |Key to check|
Returns: True if an item with the key supplied is in the map



---
##### M:LanguageExt.Map.setItem``2(LanguageExt.Map{``0,``1},``0,``1)

 Atomically updates an existing item 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map.trySetItem``2(LanguageExt.Map{``0,``1},``0,``1)

 Atomically updates an existing item, unless it doesn't exist, in which case it is ignored 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the value is null

Returns: New Map with the item added



---
##### M:LanguageExt.Map.trySetItem``2(LanguageExt.Map{``0,``1},``0,System.Func{``1,``1})

 Atomically sets an item by first retrieving it, applying a map (Some), and then putting it back. Silently fails if the value doesn't exist. 

|Name | Description |
|-----|------|
|key: |Key to set|
[[T:System.Exception|T:System.Exception]]: Throws Exception if Some returns null

|Name | Description |
|-----|------|
|Some: |delegate to map the existing value to a new one before setting|
Returns: New map with the item set



---
##### M:LanguageExt.Map.trySetItem``2(LanguageExt.Map{``0,``1},``0,System.Func{``1,``1},System.Func{LanguageExt.Map{``0,``1},LanguageExt.Map{``0,``1}})

 Atomically sets an item by first retrieving it, applying a map, and then putting it back. Calls the None delegate to return a new map if the item can't be found 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|Some: |delegate to map the existing value to a new one before setting|
|Name | Description |
|-----|------|
|None: |delegate to return a new map if the item can't be found|
[[T:System.Exception|T:System.Exception]]: Throws Exception if Some returns null

[[T:System.Exception|T:System.Exception]]: Throws Exception if None returns null

Returns: New map with the item set



---
##### M:LanguageExt.Map.setItems``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Tuple{``0,``1}})

 Atomically sets a series of items using the Tuples provided 

|Name | Description |
|-----|------|
|items: |Items to set|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if any of the keys aren't in the map

Returns: New map with the items set



---
##### M:LanguageExt.Map.setItems``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{``0,``1}})

 Atomically sets a series of items using the KeyValuePairs provided 

|Name | Description |
|-----|------|
|items: |Items to set|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if any of the keys aren't in the map

Returns: New map with the items set



---
##### M:LanguageExt.Map.trySetItems``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Tuple{``0,``1}})

 Atomically sets a series of items using the Tuples provided. 

|Name | Description |
|-----|------|
|items: |Items to set|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if any of the keys aren't in the map

Returns: New map with the items set



---
##### M:LanguageExt.Map.trySetItems``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{``0,``1}})

 Atomically sets a series of items using the KeyValuePairs provided. If any of the items don't exist then they're silently ignored. 

|Name | Description |
|-----|------|
|items: |Items to set|
Returns: New map with the items set



---
##### M:LanguageExt.Map.trySetItems``2(LanguageExt.Map{``0,``1},System.Collections.Generic.IEnumerable{``0},System.Func{``1,``1})

 Atomically sets a series of items using the keys provided to find the items and the Some delegate maps to a new value. If the items don't exist then they're silently ignored. 

|Name | Description |
|-----|------|
|keys: |Keys of items to set|
|Name | Description |
|-----|------|
|Some: |Function map the existing item to a new one|
Returns: New map with the items set



---
##### M:LanguageExt.Map.find``2(LanguageExt.Map{``0,``1},``0)

 Retrieve a value from the map by key 

|Name | Description |
|-----|------|
|key: |Key to find|
Returns: Found value



---
##### M:LanguageExt.Map.find``3(LanguageExt.Map{``0,``1},``0,System.Func{``1,``2},System.Func{``2})

 Retrieve a value from the map by key and pattern match the result. 

|Name | Description |
|-----|------|
|key: |Key to find|
Returns: Found value



---
##### M:LanguageExt.Map.setItem``2(LanguageExt.Map{``0,``1},``0,System.Func{``1,``1})

 Retrieve a value from the map by key, map it to a new value, put it back. 

|Name | Description |
|-----|------|
|key: |Key to find|
Returns: New map with the mapped value



---
##### M:LanguageExt.Map.findRange``2(LanguageExt.Map{``0,``1},``0,``0)

 Retrieve a range of values 

|Name | Description |
|-----|------|
|keyFrom: |Range start (inclusive)|
|Name | Description |
|-----|------|
|keyTo: |Range to (inclusive)|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keyFrom or keyTo are null

Returns: Range of values



---
##### M:LanguageExt.Map.skip``2(LanguageExt.Map{``0,``1},System.Int32)

 Skips 'amount' values and returns a new tree without the skipped values. 

|Name | Description |
|-----|------|
|amount: |Amount to skip|
Returns: New tree



---
##### M:LanguageExt.Map.iter``2(LanguageExt.Map{``0,``1},System.Action{``1})

 Atomically iterate through all key/value pairs in the map (in order) and execute an action on each 

|Name | Description |
|-----|------|
|action: |Action to execute|
Returns: Unit



---
##### M:LanguageExt.Map.iter``2(LanguageExt.Map{``0,``1},System.Action{``0,``1})

 Atomically iterate through all key/value pairs in the map (in order) and execute an action on each 

|Name | Description |
|-----|------|
|action: |Action to execute|
Returns: Unit



---
##### M:LanguageExt.Map.forall``2(LanguageExt.Map{``0,``1},System.Func{``1,System.Boolean})

 Return true if all items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:LanguageExt.Map.forall``2(LanguageExt.Map{``0,``1},System.Func{``0,``1,System.Boolean})

 Return true if all items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:LanguageExt.Map.forall``2(LanguageExt.Map{``0,``1},System.Func{System.Tuple{``0,``1},System.Boolean})

 Return true if all items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:LanguageExt.Map.forall``2(LanguageExt.Map{``0,``1},System.Func{System.Collections.Generic.KeyValuePair{``0,``1},System.Boolean})

 Return true if all items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:LanguageExt.Map.map``3(LanguageExt.Map{``0,``1},System.Func{``1,``2})

 Atomically maps the map to a new map 

Returns: Mapped items in a new map



---
##### M:LanguageExt.Map.map``3(LanguageExt.Map{``0,``1},System.Func{``0,``1,``2})

 Atomically maps the map to a new map 

Returns: Mapped items in a new map



---
##### M:LanguageExt.Map.filter``2(LanguageExt.Map{``0,``1},System.Func{``1,System.Boolean})

 Atomically filter out items that return false when a predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: New map with items filtered



---
##### M:LanguageExt.Map.filter``2(LanguageExt.Map{``0,``1},System.Func{``0,``1,System.Boolean})

 Atomically filter out items that return false when a predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: New map with items filtered



---
##### M:LanguageExt.Map.choose``2(LanguageExt.Map{``0,``1},System.Func{``1,LanguageExt.Option{``1}})

 Equivalent to map and filter but the filtering is done based on whether the returned Option is Some or None. If the item is None then it's filtered out, if not the the mapped Some value is used. 

|Name | Description |
|-----|------|
|selector: |Predicate|
Returns: Filtered map



---
##### M:LanguageExt.Map.choose``2(LanguageExt.Map{``0,``1},System.Func{``0,``1,LanguageExt.Option{``1}})

 Equivalent to map and filter but the filtering is done based on whether the returned Option is Some or None. If the item is None then it's filtered out, if not the the mapped Some value is used. 

|Name | Description |
|-----|------|
|selector: |Predicate|
Returns: Filtered map



---
##### M:LanguageExt.Map.length``2(LanguageExt.Map{``0,``1})

 Number of items in the map 



---
##### M:LanguageExt.Map.fold``3(LanguageExt.Map{``1,``2},``0,System.Func{``0,``1,``2,``0})

 Atomically folds all items in the map (in order) using the folder function provided. 

|Name | Description |
|-----|------|
|state: |Initial state|
|Name | Description |
|-----|------|
|folder: |Fold function|
Returns: Folded state



---
##### M:LanguageExt.Map.fold``3(LanguageExt.Map{``1,``2},``0,System.Func{``0,``2,``0})

 Atomically folds all items in the map (in order) using the folder function provided. 

|Name | Description |
|-----|------|
|state: |Initial state|
|Name | Description |
|-----|------|
|folder: |Fold function|
Returns: Folded state



---
##### M:LanguageExt.Map.exists``2(LanguageExt.Map{``0,``1},System.Func{``0,``1,System.Boolean})

 Return true if *any* items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:LanguageExt.Map.exists``2(LanguageExt.Map{``0,``1},System.Func{System.Tuple{``0,``1},System.Boolean})

 Return true if *any* items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:LanguageExt.Map.exists``2(LanguageExt.Map{``0,``1},System.Func{System.Collections.Generic.KeyValuePair{``0,``1},System.Boolean})

 Return true if *any* items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:LanguageExt.Map.exists``2(LanguageExt.Map{``0,``1},System.Func{``1,System.Boolean})

 Return true if *any* items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
# T:LanguageExt.Lst`1

 Immutable list 



>Wraps System.Collections.Immutable.ImmutableList



---
# T:LanguageExt.Map`2

 AVL tree implementation AVL tree is a self-balancing binary search tree. http://en.wikipedia.org/wiki/AVL_tree 



---
##### P:LanguageExt.Map`2.Item(`0)

 'this' accessor 

|Name | Description |
|-----|------|
|key: |Key|
Returns: Optional value



---
##### P:LanguageExt.Map`2.Count

 Number of items in the map 



---
##### P:LanguageExt.Map`2.Length

 Alias of Count 



---
##### M:LanguageExt.Map`2.Add(`0,`1)

 Atomically adds a new item to the map 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if the key already exists

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map`2.TryAdd(`0,`1)

 Atomically adds a new item to the map. If the key already exists, then the new item is ignored 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map`2.TryAdd(`0,`1,System.Func{LanguageExt.Map{`0,`1},`1,LanguageExt.Map{`0,`1}})

 Atomically adds a new item to the map. If the key already exists then the Fail handler is called with the unaltered map and the value already set for the key, it expects a new map returned. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
|Name | Description |
|-----|------|
|Fail: |Delegate to handle failure, you're given the unaltered map and the value already set for the key|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map`2.AddRange(System.Collections.Generic.IEnumerable{System.Tuple{`0,`1}})

 Atomically adds a range of items to the map. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of tuples to add|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if any of the keys already exist

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map`2.TryAddRange(System.Collections.Generic.IEnumerable{System.Tuple{`0,`1}})

 Atomically adds a range of items to the map. If any of the keys exist already then they're ignored. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of tuples to add|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map`2.TryAddRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})

 Atomically adds a range of items to the map. If any of the keys exist already then they're ignored. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of KeyValuePairs to add|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map`2.AddOrUpdateRange(System.Collections.Generic.IEnumerable{System.Tuple{`0,`1}})

 Atomically adds a range of items to the map. If any of the keys exist already then they're replaced. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of tuples to add|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map`2.AddOrUpdateRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})

 Atomically adds a range of items to the map. If any of the keys exist already then they're replaced. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|range: |Range of KeyValuePairs to add|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keys or values are null

Returns: New Map with the items added



---
##### M:LanguageExt.Map`2.Remove(`0)

 Atomically removes an item from the map If the key doesn't exists, the request is ignored. 

|Name | Description |
|-----|------|
|key: |Key|
Returns: New map with the item removed



---
##### M:LanguageExt.Map`2.Find(`0)

 Retrieve a value from the map by key 

|Name | Description |
|-----|------|
|key: |Key to find|
Returns: Found value



---
##### M:LanguageExt.Map`2.Find``1(`0,System.Func{`1,``0},System.Func{``0})

 Retrieve a value from the map by key and pattern match the result. 

|Name | Description |
|-----|------|
|key: |Key to find|
Returns: Found value



---
##### M:LanguageExt.Map`2.SetItem(`0,`1)

 Atomically updates an existing item 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map`2.SetItem(`0,System.Func{`1,`1})

 Retrieve a value from the map by key, map it to a new value, put it back. 

|Name | Description |
|-----|------|
|key: |Key to set|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if the item isn't found

[[T:System.Exception|T:System.Exception]]: Throws Exception if Some returns null

Returns: New map with the mapped value



---
##### M:LanguageExt.Map`2.TrySetItem(`0,`1)

 Atomically updates an existing item, unless it doesn't exist, in which case it is ignored 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the value is null

Returns: New Map with the item added



---
##### M:LanguageExt.Map`2.TrySetItem(`0,System.Func{`1,`1})

 Atomically sets an item by first retrieving it, applying a map, and then putting it back. Silently fails if the value doesn't exist 

|Name | Description |
|-----|------|
|key: |Key to set|
|Name | Description |
|-----|------|
|Some: |delegate to map the existing value to a new one before setting|
[[T:System.Exception|T:System.Exception]]: Throws Exception if Some returns null

[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New map with the item set



---
##### M:LanguageExt.Map`2.TrySetItem(`0,System.Func{`1,`1},System.Func{LanguageExt.Map{`0,`1},LanguageExt.Map{`0,`1}})

 Atomically sets an item by first retrieving it, applying a map, and then putting it back. Calls the None delegate to return a new map if the item can't be found 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|Some: |delegate to map the existing value to a new one before setting|
|Name | Description |
|-----|------|
|None: |delegate to return a new map if the item can't be found|
[[T:System.Exception|T:System.Exception]]: Throws Exception if Some returns null

[[T:System.Exception|T:System.Exception]]: Throws Exception if None returns null

Returns: New map with the item set



---
##### M:LanguageExt.Map`2.AddOrUpdate(`0,`1)

 Atomically adds a new item to the map. If the key already exists, the new item replaces it. 



>Null is not allowed for a Key or a Value

|Name | Description |
|-----|------|
|key: |Key|
|Name | Description |
|-----|------|
|value: |Value|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the key or value are null

Returns: New Map with the item added



---
##### M:LanguageExt.Map`2.AddOrUpdate(`0,System.Func{`1,`1},System.Func{`1})

 Retrieve a value from the map by key, map it to a new value, put it back. If it doesn't exist, add a new one based on None result. 

|Name | Description |
|-----|------|
|key: |Key to find|
[[T:System.Exception|T:System.Exception]]: Throws Exception if None returns null

[[T:System.Exception|T:System.Exception]]: Throws Exception if Some returns null

Returns: New map with the mapped value



---
##### M:LanguageExt.Map`2.AddOrUpdate(`0,System.Func{`1,`1},`1)

 Retrieve a value from the map by key, map it to a new value, put it back. If it doesn't exist, add a new one based on None result. 

|Name | Description |
|-----|------|
|key: |Key to find|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException if None is null

[[T:System.Exception|T:System.Exception]]: Throws Exception if Some returns null

Returns: New map with the mapped value



---
##### M:LanguageExt.Map`2.FindRange(`0,`0)

 Retrieve a range of values 

|Name | Description |
|-----|------|
|keyFrom: |Range start (inclusive)|
|Name | Description |
|-----|------|
|keyTo: |Range to (inclusive)|
[[T:System.ArgumentNullException|T:System.ArgumentNullException]]: Throws ArgumentNullException the keyFrom or keyTo are null

Returns: Range of values



---
##### M:LanguageExt.Map`2.Skip(System.Int32)

 Skips 'amount' values and returns a new tree without the skipped values. 

|Name | Description |
|-----|------|
|amount: |Amount to skip|
Returns: New tree



---
##### M:LanguageExt.Map`2.ContainsKey(`0)

 Checks for existence of a key in the map 

|Name | Description |
|-----|------|
|key: |Key to check|
Returns: True if an item with the key supplied is in the map



---
##### M:LanguageExt.Map`2.Contains(`0,`1)

 Checks for existence of a key in the map 

|Name | Description |
|-----|------|
|key: |Key to check|
Returns: True if an item with the key supplied is in the map



---
##### M:LanguageExt.Map`2.Clear

 Clears all items from the map 



>Functionally equivalent to calling Map.empty as the original structure is untouched

Returns: Empty map



---
##### M:LanguageExt.Map`2.AddRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})

 Atomically adds a range of items to the map 

|Name | Description |
|-----|------|
|range: |Range of KeyValuePairs to add|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if any of the keys already exist

Returns: New Map with the items added



---
##### M:LanguageExt.Map`2.SetItems(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})

 Atomically sets a series of items using the KeyValuePairs provided 

|Name | Description |
|-----|------|
|items: |Items to set|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if any of the keys aren't in the map

Returns: New map with the items set



---
##### M:LanguageExt.Map`2.SetItems(System.Collections.Generic.IEnumerable{System.Tuple{`0,`1}})

 Atomically sets a series of items using the Tuples provided. 

|Name | Description |
|-----|------|
|items: |Items to set|
[[T:System.ArgumentException|T:System.ArgumentException]]: Throws ArgumentException if any of the keys aren't in the map

Returns: New map with the items set



---
##### M:LanguageExt.Map`2.TrySetItems(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})

 Atomically sets a series of items using the KeyValuePairs provided. If any of the items don't exist then they're silently ignored. 

|Name | Description |
|-----|------|
|items: |Items to set|
Returns: New map with the items set



---
##### M:LanguageExt.Map`2.TrySetItems(System.Collections.Generic.IEnumerable{System.Tuple{`0,`1}})

 Atomically sets a series of items using the Tuples provided If any of the items don't exist then they're silently ignored. 

|Name | Description |
|-----|------|
|items: |Items to set|
Returns: New map with the items set



---
##### M:LanguageExt.Map`2.TrySetItems(System.Collections.Generic.IEnumerable{`0},System.Func{`1,`1})

 Atomically sets a series of items using the keys provided to find the items and the Some delegate maps to a new value. If the items don't exist then they're silently ignored. 

|Name | Description |
|-----|------|
|keys: |Keys of items to set|
|Name | Description |
|-----|------|
|Some: |Function map the existing item to a new one|
Returns: New map with the items set



---
##### M:LanguageExt.Map`2.RemoveRange(System.Collections.Generic.IEnumerable{`0})

 Atomically removes a set of keys from the map 

|Name | Description |
|-----|------|
|keys: |Keys to remove|
Returns: New map with the items removed



---
##### M:LanguageExt.Map`2.Contains(System.Collections.Generic.KeyValuePair{`0,`1})

 Returns true if a Key/Value pair exists in the map 

|Name | Description |
|-----|------|
|pair: |Pair to find|
Returns: True if exists, false otherwise



---
##### M:LanguageExt.Map`2.TryGetValue(`0,`1@)

 TryGetValue 

|Name | Description |
|-----|------|
|key: ||
|Name | Description |
|-----|------|
|value: ||
Returns: 



---
##### P:LanguageExt.Map`2.Keys

 Enumerable of map keys 



---
##### P:LanguageExt.Map`2.Values

 Enumerable of map values 



---
##### M:LanguageExt.Map`2.GetEnumerator

 GetEnumerator - IEnumerable interface 



---
##### M:LanguageExt.Map`2.System#Collections#IEnumerable#GetEnumerator

 GetEnumerator - IEnumerable interface 



---
##### M:LanguageExt.MapModule.FindRange``2(LanguageExt.Map{``0,``1},``0,``0,System.Collections.Generic.Comparer{``0})

 TODO: I suspect this is suboptimal, it would be better with a customer Enumerator that maintains a stack of nodes to retrace. 



---
##### P:LanguageExt.ICluster.Config

 Cluster configuration 



---
##### P:LanguageExt.ICluster.NodeName

 Name of this node in the cluster. It must be unique in the cluster. It must also be a valid process-name as this will be used as the 'root' process identifier. 



---
##### M:LanguageExt.ICluster.Connect

 Connect to cluster 



---
##### M:LanguageExt.ICluster.Disconnect

 Disconnect from cluster 



---
##### M:LanguageExt.ICluster.PublishToChannel(System.String,System.Object)

 Publish data to a named channel 



---
##### M:LanguageExt.ICluster.SubscribeToChannel(System.String,System.Type)

 Subscribe to a named channel 



---
##### M:LanguageExt.ICluster.SubscribeToChannel``1(System.String)

 Subscribe to a named channel 



---
##### M:LanguageExt.ICluster.SetValue(System.String,System.Object)

 Set a value by key 

|Name | Description |
|-----|------|
|key: ||
|Name | Description |
|-----|------|
|value: ||


---
##### M:LanguageExt.ICluster.GetValue``1(System.String)

 Get a value by key 



---
##### M:LanguageExt.ICluster.Exists(System.String)

 Check if a key exists 



---
##### M:LanguageExt.ICluster.Enqueue(System.String,System.Object)

 Enqueue a message 



---
##### M:LanguageExt.ICluster.Dequeue``1(System.String)

 Dequeue a message 



---
##### M:LanguageExt.ICluster.GetQueue``1(System.String)

 Get queue by key 



---
##### M:LanguageExt.ClusterFactory.RegisterProvider(System.String,System.Func{LanguageExt.ClusterConfig,LanguageExt.ICluster})

 Provider registration 

|Name | Description |
|-----|------|
|name: |Name|
|Name | Description |
|-----|------|
|provider: |Function that generates a new cluster based on provided config|
Returns: Unit



---
##### M:LanguageExt.ClusterFactory.CreateCluster(System.String,LanguageExt.ClusterConfig)

 Create a process cluster 

|Name | Description |
|-----|------|
|providerName: ||
|Name | Description |
|-----|------|
|config: ||
Returns: ICluster



---
##### M:LanguageExt.OptionUnsafe`1.IfSomeUnsafe(System.Func{`0,LanguageExt.Unit})

 Invokes the someHandler if OptionUnsafe is in the Some state, otherwise nothing happens. 



---
##### M:LanguageExt.OptionUnsafe`1.IfSomeUnsafe(System.Action{`0})

 Invokes the someHandler if OptionUnsafe is in the Some state, otherwise nothing happens. 



---
# T:LanguageExt.IntegerRange

 Represents a range of integers lazily. 



---
##### P:LanguageExt.IntegerRange.From

 First integer in the range 



---
##### P:LanguageExt.IntegerRange.Count

 Count of integers in the range 



---
##### P:LanguageExt.IntegerRange.Step

 Step size between integers 



---
# T:LanguageExt.CharRange

 Represents a range of chars lazily. 



---
##### P:LanguageExt.CharRange.From

 First char in the range 



---
##### P:LanguageExt.CharRange.To

 Last (and inclusive) in the range 



---
# T:LanguageExt.Reader`2

 The reader monad Allows for an 'environment' value to be carried through bind functions 



---
# T:LanguageExt.ReaderResult`1

 State result. 



---
# T:LanguageExt.ReaderExt

 Reader monad extensions 



---
##### M:LanguageExt.ReaderExt.Select``3(LanguageExt.Reader{``0,``1},System.Func{``1,``2})

 Select 



---
##### M:LanguageExt.ReaderExt.SelectMany``4(LanguageExt.Reader{``0,``1},System.Func{``1,LanguageExt.Reader{``0,``2}},System.Func{``1,``2,``3})

 Select Many 



---
##### M:LanguageExt.ReaderExt.SelectMany``5(LanguageExt.Reader{``0,``2},System.Func{``2,LanguageExt.Writer{``1,``3}},System.Func{``2,``3,``4})

 Select Many 



---
##### M:LanguageExt.ReaderExt.SelectMany``5(LanguageExt.Reader{``0,``2},System.Func{``2,LanguageExt.State{``1,``3}},System.Func{``2,``3,``4})

 Select Many 



---
##### M:LanguageExt.Set.compare``1(System.Collections.Immutable.IImmutableSet{``0},System.Collections.Immutable.IImmutableSet{``0})

 Returns true if both sets contain the same elements 



---
##### M:LanguageExt.Set.difference``1(System.Collections.Immutable.IImmutableSet{``0},System.Collections.Immutable.IImmutableSet{``0})

 Returns setA - setB. Only the items in setA that are not in setB will be left. 



---
##### M:LanguageExt.Set.union``1(System.Collections.Immutable.IImmutableSet{``0},System.Collections.Immutable.IImmutableSet{``0})

 Create a new set that contains all elements of both sets 



---
##### M:LanguageExt.Set.intersect``1(System.Collections.Immutable.IImmutableSet{``0},System.Collections.Immutable.IImmutableSet{``0})

 Returns the elements that are in both setA and setB 



---
# T:LanguageExt.Set`1

 Immutable set 



>Wraps System.Collections.Immutable.ImmutableHashSet



---
##### M:LanguageExt.Set`1.System#Collections#Immutable#IImmutableSet{T}#Union(System.Collections.Generic.IEnumerable{`0})

 Create a new set that contains all elements of both sets 



---
##### M:LanguageExt.Either`2.IfLeft(System.Func{`1})

 Matches on Left only. Therefore Right is an identity function. 



---
##### M:LanguageExt.Either`2.IfLeft(`1)

 Matches on Left only. Therefore Right is an identity function. 



---
##### M:LanguageExt.Either`2.IfRight(System.Action{`1})

 Invokes the rightHandler if Either is in the Right state, otherwise nothing happens. 



---
##### M:LanguageExt.Option`1.MatchUntyped``1(System.Func{System.Object,``0},System.Func{``0})

 Untyped check 



>May also return null

Returns: R



---
##### M:LanguageExt.Option`1.IfSome(System.Action{`0})

 Invokes the someHandler if Option is in the Some state, otherwise nothing happens. 



---
##### M:LanguageExt.Option`1.IfSome(System.Func{`0,LanguageExt.Unit})

 Invokes the someHandler if Option is in the Some state, otherwise nothing happens. 



---
# T:LanguageExt.Rws`4

 Reader Writer State monad 



---
# T:LanguageExt.RwsResult`3

 RWS result. 



---
# T:LanguageExt.State`2





---
# T:LanguageExt.StateResult`2

 State result. 



---
##### M:LanguageExt.StateExt.SelectMany``5(LanguageExt.State{``0,``2},System.Func{``2,LanguageExt.Reader{``1,``3}},System.Func{``2,``3,``4})

 Select Many 



---
##### M:LanguageExt.StateExt.SelectMany``5(LanguageExt.State{``0,``2},System.Func{``2,LanguageExt.Writer{``1,``3}},System.Func{``2,``3,``4})

 Select Many 



---
# T:LanguageExt.Try`1

 Try delegate 



---
# T:LanguageExt.TryResult`1

 Holds the state of the Try post invocation. 



---
# T:LanguageExt.TryOption`1

 TryOption delegate 



---
# T:LanguageExt.TryOptionResult`1

 Holds the state of the TryOption post invocation. 



---
# T:LanguageExt.Writer`2

 Writer monad 



---
# T:LanguageExt.WriterExt

 Writer extension methods 



---
##### M:LanguageExt.WriterExt.Select``3(LanguageExt.Writer{``0,``1},System.Func{``1,``2})

 Select 



---
##### M:LanguageExt.WriterExt.SelectMany``4(LanguageExt.Writer{``0,``1},System.Func{``1,LanguageExt.Writer{``0,``2}},System.Func{``1,``2,``3})

 Select Many 



---
##### M:LanguageExt.WriterExt.SelectMany``5(LanguageExt.Writer{``0,``2},System.Func{``2,LanguageExt.Reader{``1,``3}},System.Func{``2,``3,``4})

 Select Many 



---
##### M:LanguageExt.WriterExt.SelectMany``5(LanguageExt.Writer{``0,``2},System.Func{``2,LanguageExt.State{``1,``3}},System.Func{``2,``3,``4})

 Select Many 



---
##### M:ExceptionExt.Match``1(System.Exception)

 Pattern matching for exceptions. This is to aid expression based error handling. 



---
##### M:__MapExt.Map``3(LanguageExt.Map{``0,``1},System.Func{``1,``2})

 Atomically maps the map to a new map 

Returns: Mapped items in a new map



---
##### M:__MapExt.Map``3(LanguageExt.Map{``0,``1},System.Func{``0,``1,``2})

 Atomically maps the map to a new map 

Returns: Mapped items in a new map



---
##### M:__MapExt.Count``2(LanguageExt.Map{``0,``1})

 Number of items in the map 



---
##### M:__MapExt.Select``3(LanguageExt.Map{``0,``1},System.Func{``1,``2})

 Atomically maps the map to a new map 

Returns: Mapped items in a new map



---
##### M:__MapExt.Select``3(LanguageExt.Map{``0,``1},System.Func{``0,``1,``2})

 Atomically maps the map to a new map 

Returns: Mapped items in a new map



---
##### M:__MapExt.Where``2(LanguageExt.Map{``0,``1},System.Func{``1,System.Boolean})

 Atomically filter out items that return false when a predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: New map with items filtered



---
##### M:__MapExt.Where``2(LanguageExt.Map{``0,``1},System.Func{``0,``1,System.Boolean})

 Atomically filter out items that return false when a predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: New map with items filtered



---
##### M:__MapExt.Filter``2(LanguageExt.Map{``0,``1},System.Func{``1,System.Boolean})

 Atomically filter out items that return false when a predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: New map with items filtered



---
##### M:__MapExt.Filter``2(LanguageExt.Map{``0,``1},System.Func{``0,``1,System.Boolean})

 Atomically filter out items that return false when a predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: New map with items filtered



---
##### M:__MapExt.ForAll``2(LanguageExt.Map{``0,``1},System.Func{``0,``1,System.Boolean})

 Return true if all items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:__MapExt.ForAll``2(LanguageExt.Map{``0,``1},System.Func{System.Tuple{``0,``1},System.Boolean})

 Return true if all items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:__MapExt.ForAll``2(LanguageExt.Map{``0,``1},System.Func{System.Collections.Generic.KeyValuePair{``0,``1},System.Boolean})

 Return true if *all* items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:__MapExt.ForAll``2(LanguageExt.Map{``0,``1},System.Func{``1,System.Boolean})

 Return true if all items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:__MapExt.Exists``2(LanguageExt.Map{``0,``1},System.Func{``0,``1,System.Boolean})

 Return true if *any* items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:__MapExt.Exists``2(LanguageExt.Map{``0,``1},System.Func{System.Tuple{``0,``1},System.Boolean})

 Return true if *any* items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:__MapExt.Exists``2(LanguageExt.Map{``0,``1},System.Func{System.Collections.Generic.KeyValuePair{``0,``1},System.Boolean})

 Return true if *any* items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:__MapExt.Exists``2(LanguageExt.Map{``0,``1},System.Func{``1,System.Boolean})

 Return true if *any* items in the map return true when the predicate is applied 

|Name | Description |
|-----|------|
|pred: |Predicate|
Returns: True if all items in the map return true when the predicate is applied



---
##### M:__MapExt.Iter``2(LanguageExt.Map{``0,``1},System.Action{``0,``1})

 Atomically iterate through all key/value pairs in the map (in order) and execute an action on each 

|Name | Description |
|-----|------|
|action: |Action to execute|
Returns: Unit



---
##### M:__MapExt.Iter``2(LanguageExt.Map{``0,``1},System.Action{``1})

 Atomically iterate through all values in the map (in order) and execute an action on each 

|Name | Description |
|-----|------|
|action: |Action to execute|
Returns: Unit



---
##### M:__MapExt.Iter``2(LanguageExt.Map{``0,``1},System.Action{System.Tuple{``0,``1}})

 Atomically iterate through all key/value pairs (as tuples) in the map (in order) and execute an action on each 

|Name | Description |
|-----|------|
|action: |Action to execute|
Returns: Unit



---
##### M:__MapExt.Iter``2(LanguageExt.Map{``0,``1},System.Action{System.Collections.Generic.KeyValuePair{``0,``1}})

 Atomically iterate through all key/value pairs in the map (in order) and execute an action on each 

|Name | Description |
|-----|------|
|action: |Action to execute|
Returns: Unit



---
##### M:__MapExt.Choose``2(LanguageExt.Map{``0,``1},System.Func{``0,``1,LanguageExt.Option{``1}})

 Equivalent to map and filter but the filtering is done based on whether the returned Option is Some or None. If the item is None then it's filtered out, if not the the mapped Some value is used. 

|Name | Description |
|-----|------|
|selector: |Predicate|
Returns: Filtered map



---
##### M:__MapExt.Choose``2(LanguageExt.Map{``0,``1},System.Func{``1,LanguageExt.Option{``1}})

 Equivalent to map and filter but the filtering is done based on whether the returned Option is Some or None. If the item is None then it's filtered out, if not the the mapped Some value is used. 

|Name | Description |
|-----|------|
|selector: |Predicate|
Returns: Filtered map



---
##### M:__MapExt.Fold``3(LanguageExt.Map{``0,``1},``2,System.Func{``2,``0,``1,``2})

 Atomically folds all items in the map (in order) using the folder function provided. 

|Name | Description |
|-----|------|
|state: |Initial state|
|Name | Description |
|-----|------|
|folder: |Fold function|
Returns: Folded state



---
##### M:__MapExt.Fold``3(LanguageExt.Map{``0,``1},``2,System.Func{``2,``1,``2})

 Atomically folds all items in the map (in order) using the folder function provided. 

|Name | Description |
|-----|------|
|state: |Initial state|
|Name | Description |
|-----|------|
|folder: |Fold function|
Returns: Folded state



---
##### M:__EnumnerableExt.Match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching 



---
##### M:__EnumnerableExt.Match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching 



---
##### M:__EnumnerableExt.Match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching TODO: Optimise these, too many repeated pulls from the IEnumerable 



---
##### M:__EnumnerableExt.Match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching TODO: Optimise these, too many repeated pulls from the IEnumerable 



---
##### M:__EnumnerableExt.Match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching TODO: Optimise these, too many repeated pulls from the IEnumerable 



---
##### M:__EnumnerableExt.Match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching TODO: Optimise these, too many repeated pulls from the IEnumerable 



---
##### M:__EnumnerableExt.Match``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1},System.Func{``0,``1},System.Func{``0,``0,``1},System.Func{``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``0,``1},System.Func{``0,``0,``0,``0,``0,``0,``1},System.Func{``0,System.Collections.Generic.IEnumerable{``0},``1})

 List matching TODO: Optimise these, too many repeated pulls from the IEnumerable 



---
# T:__TryExt

 Extension methods for the Try monad 



---
##### M:__TryExt.IfSucc``1(LanguageExt.Try{``0},System.Action{``0})

 Invokes the succHandler if Try is in the Success state, otherwise nothing happens. 



---
##### M:__TryExt.IfFail``1(LanguageExt.Try{``0},``0)

 Returns the Succ(value) of the Try or a default if it's Fail 



---
##### M:__TryExt.IfFail``1(LanguageExt.Try{``0},System.Func{``0})

 Returns the Succ(value) of the Try or a default if it's Fail 



---
# T:__TryOptionExt

 Extension methods for the TryOption monad 



---
##### M:__TryOptionExt.Failure``1(LanguageExt.TryOption{``0},``0)

 Returns the Some(value) of the TryOption or a default if it's None or Fail 



---
##### M:__TryOptionExt.Failure``1(LanguageExt.TryOption{``0},System.Func{``0})

 Returns the Some(value) of the TryOption or a default if it's None or Fail 



---
##### M:__TryOptionExt.IfSome``1(LanguageExt.TryOption{``0},System.Func{``0,LanguageExt.Unit})

 Invokes the someHandler if TryOption is in the Some state, otherwise nothing happens. 



---
##### M:__TryOptionExt.IfSome``1(LanguageExt.TryOption{``0},System.Action{``0})

 Invokes the someHandler if TryOption is in the Some state, otherwise nothing happens. 



---
##### M:__TryOptionExt.IfNone``1(LanguageExt.TryOption{``0},``0)

 Returns the Some(value) of the TryOption or a default if it's None or Fail 



---
##### M:__TryOptionExt.IfNone``1(LanguageExt.TryOption{``0},System.Func{``0})

 Returns the Some(value) of the TryOption or a default if it's None or Fail 



---


