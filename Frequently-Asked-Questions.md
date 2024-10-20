* [Where is `Result`]()

# Where is `Result`?  

`Result` was removed from `v5` of language-ext because there was constant confusion about its role.  `Result` was originally intended simply as an intermediate type for the `Try*` lambda-based types and not for public consumption.  Unfortunately most people didn't read the documentation and used it thinking it had the same status as `Either`, `Option`, etc.

The options were to either keep the type and develop it fully or remove it completely.

The reasons for removal are:

* I don't like naming commonly used types in a way that is likely to clash with other common libraries (which is why `Result` was originally parked in another namespace).  
  * `Result` is such a common name that name clashes are likely
* Another type already does what everybody wants `Result` to do.  It's called `Fin<A>` and was named based on the French for 'end', 'finished', 'final', ... i.e. *Result*.
  * This is name that is unlikely to clash and is happily slightly less typing.
