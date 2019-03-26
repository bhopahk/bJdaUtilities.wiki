The [`Messenger`](https://jd.bhop.me/bjdautilities/me/bhop/bjdautilities/Messenger.html) class is a simple, standalone messaging agent.

> The messenger makes heavy usage of the `EditableMessage` class, so it should be reviewed [here](https://github.com/bhopahk/bJdaUtilities/wiki/Editable-Messages) if you do not have a solid understanding of them.

To use, first create an instance of the `Messenger` class:
```java
import me.bhop.bjdautilities.Messenger;

Messenger messenger = new Messenger();
```
The messenger uses a thread pool for executing deletions and callbacks. If you do not supply an override, the messenger will create a pool of 2 threads. If you would like to change the number, you may supply an integer to the constructor as so:
```java
Messenger messenger = new Messenger(5); 
// This would create a messenger with a thread pool count of 5.
```

> All messenger methods which do not have a deletion callback will return an `EditableMessage`

# Simple Messaging
The messenger provides methods to send and forget `String` messages as well as `MessageEmbed`s. The only requirements of sending a message are a channel and a message, as shown below.

```java
import me.bhop.bjdautilities.Messenger;
import me.bhop.bjdautilities.EditableMessage;
import net.dv8tion.jda.core.entities.TextChannel;
import net.dv8tion.jda.core.entities.MessageEmbed;

Messenger messenger; // an instance of the messenger.
TextChannel channel; // a text channel to send to.

EditableMessage sentString = messenger.sendMessage(channel, "Hello, World!");

EditableMessage sentEmbed = messenger.sendEmbed(channel, 
    new EmbedBuilder().setTitle("Hello, World!").build());
```

# Automatic Deletion
In addition to simple messaging, you may supply a lifetime to a message being sent which will result in the message being deleted automatically when that timer runs out. The example above has been changed to remove the messages after 10 seconds:

> It is not recommended to set the timeout to anything below ~3 seconds due to rate limiting and readability.

```java
import me.bhop.bjdautilities.Messenger;
import me.bhop.bjdautilities.EditableMessage;
import net.dv8tion.jda.core.entities.TextChannel;
import net.dv8tion.jda.core.entities.MessageEmbed;

Messenger messenger; // an instance of the messenger.
TextChannel channel; // a text channel to send to.

EditableMessage sentString = messenger.sendMessage(channel, "Hello, World!", 10);

EditableMessage sentEmbed = messenger.sendEmbed(channel, 
    new EmbedBuilder().setTitle("Hello, World!").build(), 10);
```

# Deletion Callbacks

If you wish to run code when a message lifetime expires, you may add a deletion callback to the send method. The previous example has been modified to print "Hello world has been deleted" to the console when they are removed:

> Due to a limitation with JDA, you cannot execute and `RestAction` inside a callback. A workaround might be added in the future.

```java
import me.bhop.bjdautilities.Messenger;
import me.bhop.bjdautilities.EditableMessage;
import net.dv8tion.jda.core.entities.TextChannel;
import net.dv8tion.jda.core.entities.MessageEmbed;

Messenger messenger; // an instance of the messenger.
TextChannel channel; // a text channel to send to.

EditableMessage sentString = messenger.sendMessage(channel, "Hello, World!", 10,
    channel -> System.out.println("Hello world has been deleted"));

EditableMessage sentEmbed = messenger.sendEmbed(channel, 
    new EmbedBuilder().setTitle("Hello, World!").build(), 10,
    channel -> System.out.println("Hello world has been deleted"));
```

> If you would like to send a compiled `Message`, you may use [these](https://jd.bhop.me/bjdautilities/me/bhop/bjdautilities/Messenger.html#sendMessage-net.dv8tion.jda.core.entities.TextChannel-net.dv8tion.jda.core.entities.Message-int-) [two](https://jd.bhop.me/bjdautilities/me/bhop/bjdautilities/Messenger.html#sendMessage-net.dv8tion.jda.core.entities.TextChannel-net.dv8tion.jda.core.entities.Message-int-java.util.function.Consumer-) methods to do so, however you must supply a lifetime as well. This is subject to change in the future.