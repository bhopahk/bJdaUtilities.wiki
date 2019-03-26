The [`EditableMessage`](https://jd.bhop.me/bjdautilities/me/bhop/bjdautilities/EditableMessage.html) class is a wrapper around the `Message` class which provides simpler methods to update messages, set repeating updates, and more.

> If you are ever in need of the underlying `Message`, you can fetch it with [`EditableMessage#getMessage`](https://jd.bhop.me/bjdautilities/me/bhop/bjdautilities/EditableMessage.html#getMessage--).

To create a message, simply pass the `Message` in question into the constructor as shown:
```java
import me.bhop.bjdautilities.EditableMessage;
import net.dv8tion.jda.core.entities.Message;

Message message; // A pre-sent message.
EditableMessage editableMessage = new EditableMessage(message);
```

Once you have an EditableMessage instance, there is a variety of actions you may run on it.

Set the content of the message:
```java
import me.bhop.bjdautilities.EditableMessage;
import net.dv8tion.jda.core.entities.EmbedBuilder;

EditableMessage message;

// To set the string content.
message.setContent("new content");

// To set the embed content.
message.setContent(new EmbedBuilder().setDescription("new content").build()); 
```

You can easily create a repeating update on the message as well:
```java
import me.bhop.bjdautilities.EditableMessage;
import net.dv8tion.jda.core.entities.EmbedBuilder;

EditableMessage message;

// To start a repeating update (this can be done for an embed as well).
message.setTextRepeat(() -> {
    return "new content"; // This is a Supplier<String>
});

// To stop a repeating message.
message.cancelUpdater();
```
> It is not recommended to set the interval to anything lower than ~5 seconds due to rate limiting.

If you need to refresh the delegate `Message`, that can be done with [`EditableMessage#refreshMessage(JDA)`](https://jd.bhop.me/bjdautilities/me/bhop/bjdautilities/EditableMessage.html#refreshMessage-net.dv8tion.jda.core.JDA-). This is required to fetch new reactions since the message was sent.


