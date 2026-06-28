The `Message` API is PowerLib's cross-platform messaging layer. You write a message once — with legacy `&` codes, `&#RRGGBB` hex, or [MiniMessage](https://docs.advntr.dev/minimessage/format.html) markup — and it renders identically on **Bukkit/Spigot/Paper**, **BungeeCord**, and **Velocity**. Under the hood every message is a real [Adventure](https://docs.advntr.dev/) `Component`, and delivery goes through Adventure `Audience`s resolved per platform via `ServiceLoader`.

No `ChatColor`, no `TextComponent` reflection, no per-platform `sendMessage` overloads. One class, three platforms.

> **See also:** [Getting Started](Getting-Started) for adding PowerLib to your build, and [Commands](Commands) for replying to command senders with `Message`.

---

## Contents

* [Overview](#overview)
* [Creating messages](#creating-messages)
  * [Legacy `&` codes](#legacy--codes)
  * [Hex colors](#hex-colors)
  * [MiniMessage](#minimessage)
  * [Multiline messages](#multiline-messages)
* [Placeholders](#placeholders)
* [Sending messages](#sending-messages)
  * [The `AudienceProvider` mechanism](#the-audienceprovider-mechanism)
* [Hover and click events](#hover-and-click-events)
* [Color handling and deprecations](#color-handling-and-deprecations)
* [The `powerlib-minimessage` module](#the-powerlib-minimessage-module)
* [Message method reference](#message-method-reference)
* [Platform support](#platform-support)

---

## Overview

`it.mycraft.powerlib.common.chat.Message` holds either a single line or a list of lines, each stored as an Adventure `Component`. When you build a message from a `String`, PowerLib translates color codes for you at construction time — you do not call a separate `color()` step.

```java
import it.mycraft.powerlib.common.chat.Message;

new Message("&aWelcome, &e&lHero&a!").send(player);
```

The same line of code works on a Bukkit `Player`, a Bungee `ProxiedPlayer`, or a Velocity `Player` — the call resolves the correct platform audience automatically. See [Sending messages](#sending-messages).

---

## Creating messages

### Legacy `&` codes

The constructor translates legacy ampersand codes (`&a`, `&l`, `&k`, …) into real components. Section signs (`§`) are also understood.

```java
Message msg = new Message("&cError: &7something went wrong.");
```

Color translation is **on by default**. Pass `false` as the second argument to keep the text raw (codes are left literal):

```java
new Message("Raw &c text stays literal", false).send(player);
```

### Hex colors

`&#RRGGBB` hex codes are expanded for 1.16+ clients. No prefix/suffix configuration is needed — the default `&#` syntax is built in.

```java
new Message("&#ff5555Critical &#55ff55OK").send(player);

// hex and legacy codes mix freely
new Message("&#9b59b6Premium &7rank &lactivated").send(player);
```

> Hex codes degrade gracefully: on clients/servers older than 1.16 Adventure downsamples each hex color to the nearest legacy color.

### MiniMessage

For modern tag-based markup — gradients, rainbows, named colors, decorations — use the static `Message.mini(...)` factory. This parses [MiniMessage](https://docs.advntr.dev/minimessage/format.html) and is built into every platform module; you do **not** need the optional `powerlib-minimessage` add-on for this.

```java
Message.mini("<gradient:#ff0000:#0000ff>Rainbow title</gradient>").send(player);

Message.mini("<green>Saved</green> <gray>(<bold>3</bold> entries)</gray>").send(player);

Message.mini("<rainbow>Party time!</rainbow>").broadcast();
```

`mini(...)` is overloaded for multiple lines too — see below.

### Multiline messages

Pass several strings (or a `List<String>`) and each becomes its own line. Every send method iterates the lines for you.

```java
// legacy / hex multiline
new Message(
    "&6&l== Server Rules ==",
    "&71. &fBe respectful.",
    "&72. &fNo cheating.",
    "&#ffaa003. &fHave fun!"
).send(player);

// from a config list (see Configurations)
List<String> lines = config.getStringList("messages.welcome");
new Message(lines).send(player);

// MiniMessage multiline
Message.mini(
    "<gold><bold>== Server Rules ==</bold></gold>",
    "<gray>1. <white>Be respectful.",
    "<gray>2. <white>No cheating."
).send(player);
```

---

## Placeholders

`addPlaceHolder(String placeholder, Object value)` replaces every literal occurrence of `placeholder` across **all** lines and returns the same `Message` for chaining. Replacement is **component-aware** — it runs on the parsed component tree via Adventure's `replaceText`, so it works correctly even inside colored or MiniMessage-styled text and never corrupts color codes.

```java
new Message("&aWelcome back, &e%player&a! You have &6%coins&a coins.")
        .addPlaceHolder("%player", player.getName())
        .addPlaceHolder("%coins", balance)   // any Object; converted with String.valueOf
        .send(player);
```

Placeholders work identically on MiniMessage messages:

```java
Message.mini("<green>Hello <gold>%player</gold>, rank: <rank></green>")
        .addPlaceHolder("%player", player.getName())
        .addPlaceHolder("<rank>", "VIP")
        .send(player);
```

> The method name is `addPlaceHolder` (capital **H**). The `value` may be any `Object`; it is stringified with `String.valueOf(value)`, so `null` becomes the literal text `"null"`.

---

## Sending messages

Every send method below works on all platforms. The simplest form takes the platform's command sender directly:

```java
Message msg = new Message("&aHello!");

msg.send(player);              // a Player / ProxiedPlayer / Velocity Player
msg.send(commandSender);       // any CommandSender / CommandSource
msg.sendConsole();             // the server console
```

Broadcasting:

```java
// every online player (console NOT included)
new Message("&eServer restarting in 60s").broadcast();

// only players holding a permission node
new Message("&cCheater detected in arena 3 — please investigate")
        .broadcast("staff.alerts");

// players + console, everyone
new Message("&7[&bSystem&7] Backup complete").sendAll();
```

Filtered audiences — send to exactly the senders matching a predicate:

```java
new Message("&aYou are flying.")
        .send((Predicate<Object>) sender -> sender instanceof Player p && p.isFlying());
```

If you already hold an Adventure `Audience` (for example a forwarding audience or `Audience.audience(a, b)`), pass it straight through — this overload uses **no reflection** and no provider lookup:

```java
import net.kyori.adventure.audience.Audience;

Audience group = Audience.audience(player1, player2);
new Message("&dGroup whisper").send(group);
```

### The `AudienceProvider` mechanism

`Message` never imports a single platform class. When you call `send(Object)`, `broadcast(...)`, `sendConsole()`, etc., it delegates to an `AudienceProvider` — a small interface implemented once per platform:

```java
public interface AudienceProvider {
    Audience player(Object sender);          // wrap one CommandSender / CommandSource
    Audience console();                      // the console
    Audience players();                      // all online players
    Audience all();                          // players + console
    Audience permission(String node);        // everyone with a permission
    Audience filter(Predicate<Object> p);    // everyone matching a predicate
}
```

The correct implementation is discovered at class-load time through Java's `ServiceLoader`:

```java
public final class Audiences {
    private static final AudienceProvider PROVIDER =
            ServiceLoader.load(AudienceProvider.class, Audiences.class.getClassLoader())
                    .findFirst()
                    .orElse(null);

    public static AudienceProvider getProvider() { return PROVIDER; }
}
```

Each platform module ships a `META-INF/services/it.mycraft.powerlib.common.chat.AudienceProvider` file naming its implementation, e.g. `powerlib-bukkit` registers:

```
it.mycraft.powerlib.bukkit.adapters.BukkitAudienceProvider
```

That implementation simply bridges to the platform's Adventure entry point. On Bukkit, for instance, every audience comes from the `BukkitAudiences` created when PowerLib initializes:

```java
public class BukkitAudienceProvider implements AudienceProvider {
    @Override public Audience player(Object sender) {
        return AudienceAdapter.audience((CommandSender) sender);  // PowerLib.adventure().sender(...)
    }
    @Override public Audience console()  { return AudienceAdapter.console(); }
    @Override public Audience players()  { return AudienceAdapter.players(); }
    @Override public Audience all()      { return AudienceAdapter.all(); }
    @Override public Audience permission(String node) { return AudienceAdapter.audience(node); }
    @Override public Audience filter(Predicate<Object> p) { return AudienceAdapter.audience((Predicate) p); }
}
```

**What this means for you:**
* You depend only on `powerlib-<platform>`; the matching provider is on the classpath automatically.
* `send(Object)` accepts your platform's native sender type (`CommandSender`, `ProxiedPlayer`, `CommandSource`, …) — just pass it.
* If no platform module is present (e.g. you pulled in `powerlib-common` alone in a unit test), `getProvider()` returns `null` and the provider-backed send methods become no-ops. The `send(Audience)` overload still works, because it bypasses the provider entirely.

> On Bukkit, PowerLib's `BukkitAudiences` instance is created during plugin enable. As long as you use the `powerlib-bukkit` plugin/shade as documented in [Getting Started](Getting-Started), this is already wired up.

---

## Hover and click events

`setHoverEvent` and `setClickEvent` apply to the **entire** message. You can also `append(...)` extra components or whole messages to build interactive lines.

```java
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.event.ClickEvent;
import net.kyori.adventure.text.event.HoverEvent;
import net.kyori.adventure.text.format.NamedTextColor;

new Message("&b[Click to teleport]")
        .setHoverEvent(HoverEvent.showText(Component.text("Warp to spawn")))
        .setClickEvent(ClickEvent.runCommand("/spawn"))
        .send(player);

// compose interactive parts
new Message("&7Status: ")
        .append(Component.text("ONLINE").color(NamedTextColor.GREEN))
        .send(player);
```

---

## Color handling and deprecations

### How translation works

When a `Message` is built from a `String` with coloring enabled, PowerLib runs the text through `ColorAPI` and then deserializes it with a hex-aware legacy serializer:

```java
// inside Message
LEGACY.deserialize(ColorAPI.color(ColorAPI.hex(legacy)));
//                  ^ &#RRGGBB -> §x§R§R§G§G§B§B   ^ & -> §
```

`ColorAPI` (in `it.mycraft.powerlib.common.utils`) remains the place for raw **`String`** color operations — `color(String)`, `hex(String)`, `decolor(String)` and their `List<String>` variants are fully supported and used internally.

### What's deprecated, and why

The **`TextComponent`-typed** overloads of `ColorAPI` are `@Deprecated`:

```java
@Deprecated ColorAPI.color(TextComponent)
@Deprecated ColorAPI.hex(TextComponent[, pre, post])
@Deprecated ColorAPI.decolor(TextComponent)
```

These predate the Adventure rewrite. They convert codes to **section-sign literals and wrap them back into a `TextComponent`** — which Adventure treats as plain text, not formatting. The result: the `§a` (or `§x§f§f…`) ends up **rendered as visible literal characters** in chat instead of producing a color. That historical "`§` shows up in the message" bug is exactly why they were deprecated. Do not use them — build a `Message` (or `Message.mini(...)`) instead and let it produce a properly styled component.

Likewise, these `Message` methods are now **no-ops kept only for source compatibility**, because coloring already happens at construction:

```java
@Deprecated Message#color()
@Deprecated Message#hex()
@Deprecated Message#hex(String pre, String post)
```

To strip formatting from a message, use `decolor()` (not deprecated):

```java
String plain = new Message("&aHello &lworld").decolor().getText();  // "Hello world"
```

---

## The `powerlib-minimessage` module

`powerlib-minimessage` is an **optional, platform-independent** add-on exposing one tiny helper, `MiniMessageSupport`:

```java
package it.mycraft.powerlib.minimessage;

public final class MiniMessageSupport {
    public static Component parse(String input);        // MiniMessage -> Component
    public static String    parseLegacy(String input);  // MiniMessage -> legacy §-string
}
```

```java
import it.mycraft.powerlib.minimessage.MiniMessageSupport;

Component c = MiniMessageSupport.parse("<gradient:#36d1dc:#5b86e5>Sky</gradient>");
String legacy = MiniMessageSupport.parseLegacy("<red>danger</red>");  // "§cdanger"
```

### When to use which

| You want… | Use |
| --- | --- |
| To **build and send** a MiniMessage chat message | Built-in **`Message.mini(...)`** — no extra dependency |
| A raw Adventure `Component` from MiniMessage, decoupled from `Message` (custom GUI titles, books, your own audiences) | `MiniMessageSupport.parse(...)` |
| A **legacy `§`-string** out of MiniMessage markup (feeding an old API that only takes section-sign strings — inventory titles, scoreboard lines on legacy APIs, plugin bridges) | `MiniMessageSupport.parseLegacy(...)` |

**Rule of thumb:** for normal chat output, reach for `Message.mini(...)` and skip the module. Add `powerlib-minimessage` only when you need a bare `Component`/legacy string outside the `Message` pipeline.

```xml
<dependency>
    <groupId>it.mycraft</groupId>
    <artifactId>powerlib-minimessage</artifactId>
    <version>1.3.1-SNAPSHOT</version>
    <scope>compile</scope>
</dependency>
```

> `MiniMessageSupport.parseLegacy` serializes with `LegacyComponentSerializer.legacySection()` (section signs). `Message.mini(...)`, by contrast, keeps the full component all the way to the audience and never round-trips through a legacy string, so it preserves hex and styling losslessly. Prefer it when sending.

---

## Message method reference

Class: `it.mycraft.powerlib.common.chat.Message`

### Construction

| Member | Description |
| --- | --- |
| `new Message()` | Empty message. |
| `new Message(String line)` | Single line, colors translated. |
| `new Message(String line, boolean color)` | Single line; `color=false` leaves text raw. |
| `new Message(String... lines)` | Multiline, colors translated. |
| `new Message(List<String> lines)` | Multiline, colors translated. |
| `new Message(List<String> lines, boolean color)` | Multiline; toggle color translation. |
| `static Message mini(String markup)` | Build a single-line message from MiniMessage. |
| `static Message mini(String... lines)` | Build a multiline message from MiniMessage. |
| `static Message mini(List<String> lines)` | Build a multiline message from MiniMessage. |

### Content and styling

| Method | Returns | Description |
| --- | --- | --- |
| `addPlaceHolder(String, Object)` | `Message` | Component-aware replace of a literal placeholder in all lines. |
| `set(String)` | `Message` | Replace the single line (colors translated). |
| `set(String...)` / `set(List<String>)` | `Message` | Replace the lines (colors translated). |
| `append(Component...)` | `Message` | Append components to the single line. |
| `append(Message...)` | `Message` | Append other messages to the single line. |
| `appendLines(Component...)` | `Message` | Add components as new lines. |
| `appendLines(Message...)` | `Message` | Add other messages as new lines. |
| `setHoverEvent(HoverEvent<?>)` | `Message` | Hover event for the whole message. |
| `setClickEvent(ClickEvent)` | `Message` | Click event for the whole message. |
| `decolor()` | `Message` | Strip all styling, keep plain text. |

### Reading

| Method | Returns | Description |
| --- | --- | --- |
| `getComponent()` | `Component` | The single-line component (preferred). |
| `getComponentList()` | `List<Component>` | Copy of the line components (preferred). |
| `getText()` | `String` | Single line as a legacy `§`-string. |
| `getTextList()` | `List<String>` | Lines as legacy `§`-strings. |

### Sending

| Method | Targets |
| --- | --- |
| `send(Audience)` | An explicit Adventure audience (no provider, no reflection). |
| `send(Object)` | A single platform sender (`Player` / `CommandSender` / `CommandSource`). |
| `sendConsole()` | The server console. |
| `broadcast()` | All online players (console excluded). |
| `broadcast(String node)` | All senders holding the permission node. |
| `send(Predicate<Object>)` | All senders matching the predicate. |
| `sendAll()` | All players **and** the console. |

### Deprecated (do not use)

| Member | Why |
| --- | --- |
| `color()` | No-op; colors are applied at construction. |
| `hex()` / `hex(String, String)` | No-op; hex is applied at construction. |

---

## Platform support

| Platform | Module | Adventure entry point |
| --- | --- | --- |
| Bukkit / Spigot / Paper | `powerlib-bukkit` | `BukkitAudiences` (created on plugin enable) |
| BungeeCord | `powerlib-bungee` | BungeeCord Adventure platform |
| Velocity | `powerlib-velocity` | Velocity's native Adventure support |
| MiniMessage helper (any platform) | `powerlib-minimessage` | standalone, no platform classes |

Notes:

* **Identical rendering.** Because every message is an Adventure `Component` and every platform delivers via Adventure, `&` codes, `&#RRGGBB` hex, and MiniMessage all render the same across Bukkit, Bungee, and Velocity.
* **Pick one platform module.** Depend on the `powerlib-<platform>` that matches your server. Its `AudienceProvider` is registered automatically via `META-INF/services`; you never instantiate it yourself. See [Getting Started](Getting-Started).
* **Hex on legacy versions** is downsampled to the nearest legacy color by Adventure, so hex-colored messages stay readable on pre-1.16 clients.
* **`powerlib-common` alone** (no platform) leaves `Audiences.getProvider()` as `null`; only `send(Audience)` works there. Useful for tests that assert on `getComponent()` / `getText()` without a live server.

---

*Next: [Commands](Commands) — wiring `Message` into command responses · [Getting Started](Getting-Started) — installation and shading.*
