## Messages Management

### Instantiating a Message

To obtain a `Message` object, you can simply **instantiate** it with a String (or a List<String>) inside the constructor:

```
Message msg = new Message("&cThis is a message!");
```

With a Message you can simplify tons of actions:
- Automatically **colors** the text;
- Allows you to support **multiple-lines** messages;
- Allows you to simply **send** it to someone or broadcast;

### Sending a Message

Sending a message to a player or to the console is quite easy: the `#send(CommandSender)` method can be invoked **whenever you want** to.
```
msg.send(Bukkit.getPlayer("Player"));
```

### Broadcasting a Message

You can easily broadcast a message with a very useful option: you can **decide** whether only people with **certain permissions** should receive it or not.
To do it, just invoke the `#broadcast()` method or the `#broadcast(String)` method, in which the permission is expressed as String.

### Using placeholders

If you want to add some custom variables or placeholders in your message, you might need to use the `Message#addPlaceHolder(String, Object)` syntax.
Nothing but replacing a placeholder `String` with a specific `Object` chosen by yourself: pretty easy, isn't it?

```
Message m = new Message("&cHello! My name is Alberto!").addPlaceHolder("Alberto", "Francesco");
String myString = m.getText();    // Returns "&cHello! My name is Francesco!"
```