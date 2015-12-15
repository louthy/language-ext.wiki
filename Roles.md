Eventually consistent isn't always the desired behaviour, often you want to just find a Process that does 'a thing' and you want it to do that thing now.  Roles facilitate that behaviour.  Each node in the cluster must have a role name.  Roles use the `Process.ClusterNodes` property to work out which member nodes are actually available (it's at most 3 seconds out of date, if a node has died, otherwise it's updated every second).  

If you had 10 mail-servers, you could find the least-busy SMTP process by doing something like this:
```C#
    ProcessId pid = Role.LeastBusy["mail-server"]["user"]["outbound"]["smtp"];

    tell(pid, email);
```
The first child `mail-server` is the role name (which you specify when you call `Cluster.register(...)` at the start of your app), the rest of it is a relative leaf `/user/outboud/smtp` that will refer to N processes in the `mail-server` role.  

The problem with that `ProcessId` is that you need to know about the inner workings of the mail-server node to know that the `smtp` Process is on the leaf `/user/outbound/smtp`, and that means that the Process hierarchy for the mail-server can't ever change.  However because `pid` is just a ProcessId the mail-server nodes themselves could [register](https://github.com/louthy/language-ext/wiki/Registered-processes) it instead:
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

[Registered processes](https://github.com/louthy/language-ext/wiki/Registered-processes)