The power of any actor system, especially when it comes to a changing network topology is in its message routing and dispatching. The LanguageExt.Process system has a number of mechanisms for dealing with this:

## ProcessId
A process ID is simply a wrapped string that looks like a file-path:
```
    /root/user/my-process
```
It is the simplest way of referring to another Process and can be used with all functions of the Process system.  So for example to send a message to a process you would call:
```C#
    ProcessId pid = "/root/user/my-process"
    tell(pid, "hello");
```
The `ProcessId` has lots of helpers to make it easy to construct valid IDs.

| Property or Method | Behaviour | Example | Was | Becomes |
| ------ | ------ | ------- | ------- | ------- |
| `[name]` | Create a child `ProcessId` | `var child = parent["child"]` | `/parent` | `/parent/child` |
| `Parent()` | Step up to the parent | `var parent = child.Parent()` | `/parent/child` | `/parent` |
| `GetName()` | Get the leaf `ProcessName` | `var name = pid.GetName()` | `/parent/child` | `"child"` |
| `Skip(num)` | Remove the first `num` names | `var pid = pid.Skip(2)` | `/a/b/c` | `/c` |
| `Take(num)` | Drop all after the next `num` names | `var pid = pid.Take(2)` | `/a/b/c` | `/a/b` |
| `Head()` | Take the first name | `var pid = pid.Head()` | `/a/b/c` | `/a` |
| `Tail()` | Drop all after the first name | `var pid = pid.Tail()` | `/a/b/c` | `/b/c` |
| `Count()` | Returns the number of names | `var pid = pid.Count()` | `/a/b/c` | 3 |
| `Append(pid)` | Join two ProcessIds together | `var pid = pid.Append('/c/d')` | `/a/b` | `a/b/c/d` |
| `Process.Top` | The root | `var pid = Process.Top["root"]["user"]` | n/a | `/root/user` |

__NOTE__: A `ProcessId` is made up of a series of `ProcessName` values.  A `ProcessName` can also represent a set of `ProcessId` values.  This allows a for a `ProcessId` that looks like so:
```
    /root/user/[/proc,/something]/another
```
This type of `ProcessId` is used by dispatchers to represent multiple Process endpoints in a single `ProcessId` and to allow for any functionality that uses a `ProcessId` to work with 0-n processes with the same API.

[ProcessId source](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/ProcessId.cs)

## Routers
Routers are proxy processes.  They have their own inbox, their own failure strategies, etc.  A router simply receives messages and then forwards them on based on what type of router it is.  There are two 'flavours' of routing.  One is where the router itself creates N child processes and distributes the messages it receives to those child processes.  The other is where you give it a set of ProcessIds and the router does the same.  The benefit of you giving it a set of ProcessIds is that they could be anywhere in the cluster, whereas the ones created by a router will always be in the same AppDomain.

The standard set that are provided in LanguageExt are:

| Name | Behaviour |
| ---- | --------- |
| Broadcast | Sends any received message to all routees |
| Least-busy | Finds the routees with the smallest mailbox and forwards the message to it |
| Round-robin | Sends any received message to the routees in turn |
| Random | Sends any received message to a random routee |

Here's a basic example of spawning a broadcast router that has 10 workers:
```C#
    var router = Router.broadcast("router", 10, (string msg) => Console.WriteLine(msg));
    tell(router, "Hello");
```
All built-in routers have variants for accepting a collection of routees instead, but also variants that perform mapping.  For example with `Router.broadcast(...)` there's also:
```C#
    Router.broadcastMap(...)
    Router.broadcastMapMany(...)
```
The `Map` variant will project the input message into another type before passing it on to the routees.  The `MapMany` variant will project the input message into an enumerable, and it will route those items in the enumerable as though it had received the items as messages through its inbox.

Routers are powerful as gate-keepers to more complex systems - and are very much about the receiver taking control over the incoming messages, but they are also a bottle-neck in their own right, because there is one router inbox that is doing its best to allocate the messages to routees as quickly as possible.  

* [Broadcast router source](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Router_Broadcast.cs)
* [Least-busy router source](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Router_LeastBusy.cs)
* [Random router source](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Router_Random.cs)
* [Round-robin router source](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Router_RoundRobin.cs)

## Dispatchers

Sometimes you want that decision making to be done by the _sender_, and not the receiver.  That's where dispatchers come in.  Here's an example:
```C#
    var pid1 = spawn("proc1", ... );
    var pid2 = spawn("proc2", ... );
    var pid3 = spawn("proc3", ... );

    ProcessId disptachPID = Dispatch.broadcast(pid1, pid2, pid3);
    tell(disptachPID, msg);
```
In that example 3 processes are grouped into one `ProcessId`.  You can then `tell`, `ask`, `subscribe`, etc. because it's just a regular `ProcessId`.  The Process system itself can spot that there are multiple processes referenced and it deals with it _at the time of dispatch_, without a router or proxy Process.  So 3 messages will be sent to 3 processes, and its the sender that is doing it.

In the above example `dispatchPID` looks like this:
```C#
    /disp/broadcast/[/node-name/user/pid1,/node-name/user/pid2,/node-name/user/pid3]
```
The `disp` part tells the system to use a named dispatcher, the `broadcast` part is the name of the dispatcher (you can register your own dispatchers via `Dispatch.register(...)`).  There are several built in dispatchers:  
* `Dispatch.broadcast(...)`
* `Dispatch.random(...)`
* `Dispatch.roundRobin(...)`
* `Dispatch.random(...)`
* `Dispatch.first(...)`
* `Dispatch.second(...)`
* `Dispatch.third(...)`
* `Dispatch.last(...)`

The name of the dispatcher decides the bespoke behaviour to run on the rest of the ProcessId: `[/node-name/user/pid1,/node-name/user/pid2,/node-name/user/pid3]`

[Dispatchers source](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Dispatch.cs)

## Registered processes

When you `register` a Process it does one of two things:

* If the Process is local-only, then it gets registered in an in-memory map of names to `ProcessIds`
* If the Process is visible to the cluster, then it gets registered in a Redis map of names to `ProcessIds`

The result of calling `Process.register(name)` is also a `ProcessId` that looks like this: `/disp/reg/<name>`.  As you can probably see there is a dispatcher for registered Processes called `reg`.

The default behaviour of this dispatcher is to get the full list of processes that have been registered with a specific name, and dispatch to all of them (broadcast).  This behaviour is more consistent overall, because it doesn't pass any judgement on who registered what when.  It simply realises there are multiple processes registered with the same name, and you're trying to communicate with a Process by name, and therefore that's all of them.

If you call `Process.find(name)` the system merely returns `/disp/reg/<name>` - so as processes register or deregister the number of possible destinations for a message increases and decreases dynamically.

The keen eyed amongst you may realise that if you can get N processes registering themselves as 'a named thing', then you could implement high-availability strategies.  And to that end, you can combine a registered `ProcessId` with other dispatcher behaviour.  i.e.
```C#
    ProcessId pid = Disptach.leastBusy(find("mail-server"));
    tell(pid, msg);
```
The `pid` variable above would look like this:
```C#
    /disp/least-busy/disp/reg/mail-server
```
This is actually a general feature of dispatchers that they can be combined.  You can imagine that the `reg` dispatcher returns a list of registered 'mail-server' ProcessIds and then the `least-busy` dispatcher finds out which of those mail-server processes has the smallest queue before dispatching the message.

One small side-note: In any reasonably sized system you'll want to `register` all reachable endpoints so that you don't litter your code with path construction or hard-coded `ProcessId` strings.  Therefore you'll be calling `find("name")` a lot.  Because of that you can use the short-cut: `"@name"`.  i.e.
```C#
    // This
    tell(find("name"), msg);

    // Becomes this
    tell("@name", msg);
```

You can take registered processes even further and instead of just registering a `ProcessId` that refers to a single Process, you can register a 'dispatcher' `ProcessId`.  Remember, when you call `register(name, pid)` the `pid` is a `ProcessId` and so are the special dispatcher `ProcessIds`.  So you could do this:
```C#
    var pid1 = spawn("proc1", ... );
    var pid2 = spawn("proc2", ... );
    var pid3 = spawn("proc3", ... );

    ProcessId parcelPassing = Dispatch.roundRobin(pid1,pid2,pid3);   //  /disp/round-robin/[pid1,pid2,pid3]

    var reg = register("pass-parcel", parcelPassing);
```
The value of `reg` would be:
```C#
    /disp/reg/parcel
```
If you then did a series of `tell` calls against `reg` then the messages would be sent round-robin to `pid1`, `pid2` and `pid3`.  This has very similar functionality to routers without the need for a router Process.  

If you think the implications of that through further, let's say you had two data-centres and you wanted an 'eventually consistent' system by sending the same message to both data-centres, but you wanted the least-busy of 3 nodes in each centre to receive the message.  A node in each centre could register a least-busy dispatcher `ProcessId` under the same registered name, and because the default behaviour of the registered dispatcher is to broadcast, you'd get the exact behaviour you wanted.  

Things to note are that this isn't an aliveness system (see the roles section later for that).  A registered Process is registered until:
* You call `deregisterById(pid)`
* You call `kill(pid)`
Killing a process wipes its state, inbox and registrations.  If you want to kill a process but maintain its cluster state then call: `shutdown(pid)`.
So if a registered Process is offline then its inbox will keep filling up until it comes back online - that facilitates eventually consistent behaviour.

[Register source](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Prelude_Register.cs)

## Roles
Eventually consistent isn't always the desired behaviour, often you want to just find a Process that does 'a thing' and you want it to do that thing now.  Roles facilitate that behaviour.  Each node in the cluster must have a role name.  Roles use the `Process.ClusterNodes` property to work out which member nodes are actually available (it's at most 3 seconds out of date, if a node has died, otherwise it's updated every second).  

If you had 10 mail-servers, you could find the least-busy SMTP process by doing something like this:
```C#
    ProcessId pid = Role.LeastBusy["mail-server"]["user"]["outbound"]["smtp"];

    tell(pid, email);
```
The first child `mail-server` is the role name (which you specify when you call `Cluster.register(...)` at the start of your app), the rest of it is a relative leaf `/user/outboud/smtp` that will refer to N processes in the `mail-server` role.  

The problem with that `ProcessId` is that you need to know about the inner workings of the mail-server node to know that the `smtp` Process is on the leaf `/user/outbound/smtp`, and that means that the Process hierarchy for the mail-server can't ever change.  However because `pid` is just a ProcessId the mail-server nodes themselves could register it instead:
```C#
    register("smtp", Role.LeastBusy["mail-server"]["user"]["outbound"]["smtp"]);
```
Note, even if you have 10 nodes in the `mail-server` role, and they all call `register` with the same role `ProcessId`, there will only be one value stored in the process registry.  

Then any other node that wanted to send a message to the least-busy smtp Process could call:
```C#
    tell("@smtp", msg);
```
You'll notice also that the mail-server nodes themselves have the control over how to route messages, whether it's least-busy, round-robin, etc.  They can change their strategy without it affecting the sender applications.

Although this SMTP example isn't a great one, it should indicate how you can use registered names to represent a dynamically changing set of nodes and processes in the cluster.

[Roles source](https://github.com/louthy/language-ext/blob/master/LanguageExt.Process/Role.cs)

## De-registering by name
You can also wipe all registrations for by name:
```C#
    deregisterByName(name);
```
That will clear all registrations for the name specified.  This is pretty brutal behaviour, because you don't know who else in the cluster has registered a Process and you're basically wiping their decision.  You could use it as a type of leader election system (by deregistering everyone else and registering yourself); but one thing to note is the process wouldn't be atomic, and is therefore not particularly bulletproof.