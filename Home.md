## LanguageExt.Core

Feature | Description
--------|------------
`Lst<T>` | [Immutable list](https://github.com/louthy/language-ext/wiki/List-reference)
`Map<K,V>` | Immutable map
`Set<T>` | Immutable set
`Que<T>` | Immutable queue
`Stck<T>` | Immutable stack
`Option<T>` | Option monad that can't be used with `null` values
`OptionUnsafe<T>` | Option monad that can be used with `null` values
`Either<L,R>` | Right/Left choice monad that won't accept `null` values
`EitherUnsafe<L,R>` | Right/Left choice monad that can be used with `null` values
`Try<T>` | Exception catching monad
`TryOption<T>` | Option monad with third state 'Fail' that catches exceptions
`Reader<E,T>` | Reader monad
`Writer<O,T>` | Writer monad
`State<S,T>` | State monad
`Rws<E,O,S,T>` | Reader/Writer/State monad
Monad transformers | A higher kinded type (ish)
Currying | https://en.wikipedia.org/wiki/Currying
Partial application | https://en.wikipedia.org/wiki/Partial_application
Memoization | https://en.wikipedia.org/wiki/Memoization
Improved lambda type inference | `var add = fun( (int x, int y) => x + y)`
`IObservable<T>` extensions  | 

## LanguageExt.Process
Feature | Description | Source
--------|-------------| ---------
Process system | [Overview](https://github.com/louthy/language-ext/wiki/Process-system) | [Prelude.cs](https://github.com/louthy/language-ext/edit/master/LanguageExt.Process/Prelude.cs)
ProcessIds | [Documentation](https://github.com/louthy/language-ext/wiki/Process-system-message-dispatch) | [ProcessId.cs](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/ProcessId.cs)
Registered processes | [Documentation](https://github.com/louthy/language-ext/wiki/Process-system-message-dispatch) | [Prelude_Register.cs](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Prelude_Register.cs)
Dispatchers | [Documentation](https://github.com/louthy/language-ext/wiki/Process-system-message-dispatch) | [Dispatch.cs](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Dispatch.cs)
Routers | [Documentation](https://github.com/louthy/language-ext/wiki/Process-system-message-dispatch) | [Router_Broadcast.cs](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Router_Broadcast.cs) [Router_RoundRobin.cs](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Router_RoundRobin.cs) [Router_LeastBusy.cs](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Router_LeastBusy.cs) [Router_Random.cs](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Router_Random.cs)
Roles | [Documentation](https://github.com/louthy/language-ext/wiki/Process-system-message-dispatch) | [Role.cs](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Role.cs)
