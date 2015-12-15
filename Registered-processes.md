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