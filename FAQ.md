# FAQ

Common questions when developing against PowerLib. Always check your console for stack traces first.

### Which platforms and versions are supported?

Bukkit/Spigot/**Paper 1.20.4+**, **BungeeCord**, and **Velocity 3.x**. PowerLib targets **Java 17**, so your server/proxy must run Java 17 or newer. The `powerlib-components` module additionally needs **Minecraft 1.20.5+** at runtime (it wraps DataComponents).

### Do I shade PowerLib, or run it as a plugin?

Both are supported — see **[Getting Started](Getting-Started)**:

* **Shade it** into your plugin if you want a single self-contained jar. Relocate the package to avoid clashes with other shaders.
* **Depend on it at runtime** (scope `provided`) if PowerLib is installed as its own plugin on the server.

### My colours show up as literal `&a` / `<red>` text. Why?

You are likely serializing the message as a plain string. Use the **[Messages](Messages)** API (`Message`), which renders legacy `&`, hex `&#rrggbb` and MiniMessage to real Adventure components. The legacy `ColorAPI` component helpers are deprecated for exactly this reason.

### Does the scheduler support Folia?

Yes. The Bukkit `PowerScheduler` detects Folia at runtime and routes to the region/async schedulers automatically — your code stays the same. See **[Scheduler](Scheduler)**.

### My paginated inventory does nothing when clicked.

`PagedInventoryListener` is **not** registered automatically. Register it once in your `onEnable()`:

```java
getServer().getPluginManager().registerEvents(new PagedInventoryListener(), this);
```

See **[Inventories](Inventories)**.

### My cross-server message never arrives on Bukkit.

Plugin messaging on Bukkit requires at least one **online player** to carry the packet — a backend with no players online cannot send. This is a Minecraft limitation, not a PowerLib one. See **[Cross-Server Messaging](Messaging)**.

### Do I need Nexo / ItemsAdder installed to use ItemBuilder?

No. The Nexo and ItemsAdder integrations resolve at runtime and are simply inert when those plugins are absent — `ItemBuilder` works without them. See **[Items](Items)**.

### Where do I get help?

* 💬 Discord: https://discord.gg/UMhsCZk
* 🐛 Issues: [GitHub Issues](https://github.com/albemiglio/PowerLib/issues)
