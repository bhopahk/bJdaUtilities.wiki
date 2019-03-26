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
Custom command results can be useful in many circumstances where you want to return a similar success or error between multiple commands without rewriting the code many times.

To create a custom `CommandResult`, simply create a class which implements `CommandResult`:

```java
import me.bhop.bjdautilities.command.result.CommandResult;

public class CustomResult implements CommandResult { }
``` 

> When creating custom command results, you can include fields and methods inside them for extra information and/or processing. This is shown in the [Examples](https://github.com/bhopahk/bJdaUtilities/wiki/Command-Examples).

Now that you have created a custom result, you need to add a handler for it. This is done in your `CommandHandler.Builder`:

> The handle is a [`TriConsumer<CommandResult, LoadedCommand, Message>`](https://jd.bhop.me/bjdautilities/me/bhop/bjdautilities/util/TriConsumer.html)

```java
CommandHandler handler = new CommandHandler.Builder().addResultHandler(CustomResult.class, (result, command, message) -> {
    // Handle the result here!
}).build();
```

Finally, you must return your new result from a command:
```java
import me.bhop.bjdautilities.command.annotation.Command;
import me.bhop.bjdautilities.command.annotation.Execute;
import me.bhop.bjdautilities.command.result.CommandResult;
import net.dv8tion.jda.core.entities.Member;
import net.dv8tion.jda.core.entities.Message;
import net.dv8tion.jda.core.entities.TextChannel;
import java.util.List;

@Command("helloworld")
public class HelloWorldCommand {
    @Execute
    public CommandResult onCommand(Member member, TextChannel channel, Message message, String label, List<String> args) {
        return new CustomResult();
    }
}
```