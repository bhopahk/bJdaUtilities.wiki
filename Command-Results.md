A `CommandResult` is the object returned by a command for the `CommandHandler` to decide how to reply in the channel. Unlike many command result systems, they are subclasses of [`CommandResult`](https://jd.bhop.me/bjdautilities/me/bhop/bjdautilities/command/result/CommandResult.html) which means that custom results can be added for common issues, or more custom messages.

> bJdaUtilities comes with three built in responses: `CommandResult.Success`, `CommandResult.InvalidArguments`, `CommandResult.NoPermission`.

Returning one of the built in `CommandResult`s is quite simple, simply call one of the static methods on `CommandHandler`:
```java
import me.bhop.bjdautilities.command.result.CommandResult;

CommandResult.success(); // will create an instance of the default CommandResult.Success class.
CommandResult.noPermission(); // will create an instance of the default CommandResult.NoPermission class.
CommandResult.invalidArguments(); // will create an instance of the default CommandResult.InvalidArguments class.
```

# Custom Results