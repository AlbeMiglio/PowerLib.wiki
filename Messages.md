## Messages Management

### Instantiating a Message

To obtain a `Message` object, you can simply instantiate it with a String (or a List<String>) inside the constructor:

```
Message msg = new Message("&cThis is a message!");
```

With a Message you can simplify tons of actions:
- Automatically colors the text;
- Allows you to support multiple-lines messages;
- Allows you to simply send it to someone or broadcast;

### Sending a Message

Sending a message to a player or to the console is quite easy: the `#send(CommandSender)` method can be invoked whenever you want to.
```
msg.send(Bukkit.getPlayer("Player"));
```
