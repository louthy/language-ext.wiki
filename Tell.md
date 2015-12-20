[__Source__](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Prelude_Tell.cs)

`tell` is used to send a message from one process to another (or from outside a process to a process).

The messages are sent to the process asynchronously and join the process' inbox.  The process will deal with one message from its inbox at a time.  It cannot start the next message until it's finished with a previous message.

```C#
    // Example
    var pid = spawn<string>("test", msg => Console.WriteLine(msg));

    tell(pid, "hello, world");
```

[__Source__](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Prelude_Tell.cs)