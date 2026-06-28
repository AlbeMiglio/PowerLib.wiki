# Utilities

A grab-bag of smaller helper APIs that ship with PowerLib. None of them needs bootstrapping — they are plain static helpers or simple objects you instantiate directly. If you have not set the library up yet, start with [Getting Started](Getting-Started).

| Utility | Package | Platform | Use it for |
| --- | --- | --- | --- |
| `RandomDraw` | `it.mycraft.powerlib.common.chance` | all | Weighted random selection |
| `Pair<L, R>` | `it.mycraft.powerlib.common.objects` | all | Holding two related values |
| `JSONUtils` | `it.mycraft.powerlib.common.utils` | all | Fetching/validating JSON from a URL |
| `ServerAPI` | `it.mycraft.powerlib.common.utils` | all | Detecting the running platform |
| `ReflectionAPI` | `it.mycraft.powerlib.bukkit.reflection` | Bukkit | Server version detection, NMS/OBC access |
| `PluginUpdater` | `it.mycraft.powerlib.<platform>.updater` | per-platform | Checking for a newer plugin release |

---

## RandomDraw

`RandomDraw` is a weighted random draw: you add objects with a weight, then pick one with probability proportional to its weight. Selection uses a cumulative-weight scan, so the distribution is exact and nothing is materialised into a list per draw.

Weights come in two flavours — **integer** and **decimal** — and they are kept in two separate maps. Every method takes a `boolean` flag (`useDoubleValues` / `isDoubleValue`) that selects which map it operates on. Pick one flavour for a given draw and pass the same flag consistently; mixing them means you are really maintaining two independent draws inside one object.

### Weighted selection

```java
import it.mycraft.powerlib.common.chance.RandomDraw;

RandomDraw draw = new RandomDraw();

// Integer weights: "common" is 7x as likely as "legendary"
draw.addItem("common", 70);
draw.addItem("rare", 23);
draw.addItem("legendary", 7);

String reward = (String) draw.shuffle(false); // false = use the integer map
```

`shuffle` returns `Object`, so cast to the type you put in. The weights need not sum to 100 — they are relative, and `shuffle` divides by the running total internally.

### Decimal weights

Pass `true` to operate on the decimal map. This is the right choice when your weights are fractional and you do not want them truncated:

```java
RandomDraw loot = new RandomDraw();
loot.addItem("diamond", 0.5);
loot.addItem("emerald", 2.5);
loot.addItem("gold", 97.0);

String drop = (String) loot.shuffle(true); // true = use the decimal map
```

> **Heads-up on `addItem`.** The two overloads are chosen by the *compile-time* type of the weight: `addItem(obj, 5)` adds to the integer map, `addItem(obj, 5.0)` (or a `Double`) adds to the decimal map. An integer literal will **not** land in the decimal map. If you build weights dynamically, box them explicitly (`Integer` vs `Double`) so the intended overload is picked.

### Empty / zero-weight semantics

`shuffle` returns **`null`** in two cases, and these are the contract you should code against:

- the selected map is **empty** (nothing was added for that flavour), or
- the **total weight is `<= 0`** (no positive weight to draw from — e.g. every item has weight `0`).

```java
RandomDraw empty = new RandomDraw();
Object none = empty.shuffle(false); // -> null, nothing to draw

RandomDraw zeroed = new RandomDraw();
zeroed.addItem("a", 0);
zeroed.addItem("b", 0);
Object stillNone = zeroed.shuffle(false); // -> null, total weight is 0
```

Always null-check the result before using it. Note the flag matters here too: if you added only integer weights and call `shuffle(true)`, the decimal map is empty and you get `null`.

### Inspecting the draw

```java
double total = draw.getTotalChance(false);          // sum of all integer weights
double pLegendary = draw.getProbability("legendary", false); // 0.07 in the example above
draw.removeItem("legendary", false);                // drop an entry from the integer map
```

`getProbability` returns the item's weight divided by the total (its effective draw chance), or `0.0` if the object is not present in that map.

### Thread-safety

`RandomDraw` is **not thread-safe.** It is backed by plain `HashMap`s, so concurrent `addItem` / `removeItem` from multiple threads can corrupt it; do not mutate one draw from several threads without external synchronisation. The draw itself is safe to *use* concurrently in one respect: `shuffle` sources its randomness from `ThreadLocalRandom`, so read-only `shuffle` calls from different threads do not contend on a shared `Random`. The map reads inside `shuffle` are still unsynchronised, so only share a draw across threads once you have stopped mutating it.

There is also a convenience constructor that seeds the draw from an existing map:

```java
HashMap<Object, Double> weights = new HashMap<>();
weights.put("a", 1.0);
weights.put("b", 3.0);

RandomDraw fromMap = new RandomDraw(weights, true);  // true: keep decimal weights
RandomDraw truncated = new RandomDraw(weights, false); // false: each weight is truncated via intValue()
```

### Reference

| Member | Signature | Notes |
| --- | --- | --- |
| Constructor | `RandomDraw()` | Empty draw. |
| Constructor | `RandomDraw(HashMap<Object, Double> map, boolean useDoubleValues)` | Seeds from a map. `false` truncates each weight to `int`. |
| Add | `void addItem(Object obj, Integer probability)` | Adds to the **integer** map. |
| Add | `void addItem(Object obj, Double probability)` | Adds to the **decimal** map. |
| Remove | `void removeItem(Object obj, boolean isDoubleValue)` | Removes from the selected map. |
| Draw | `Object shuffle(boolean useDoubleValues)` | Weighted pick; **`null`** if the map is empty or total weight `<= 0`. |
| Total | `Double getTotalChance(boolean useDoubleValues)` | Sum of all weights in the selected map. |
| Chance | `Double getProbability(Object obj, boolean useDoubleValues)` | `weight / total`, or `0.0` if absent. |

---

## Pair

`Pair<L, R>` is a tiny mutable holder for two related values — handy as a method return type when you would otherwise create a one-off class. It is a Lombok `@Data @AllArgsConstructor`, so the all-args constructor, getters, setters, `equals`, `hashCode` and `toString` are all generated.

```java
import it.mycraft.powerlib.common.objects.Pair;

Pair<String, Integer> entry = new Pair<>("kills", 42);

String key   = entry.getLeft();   // "kills"
Integer value = entry.getRight(); // 42

entry.setRight(43); // mutable
```

Because it is `@Data`, two pairs with equal left and right values are `equals`, so a `Pair` works as a `HashMap` key or in a `Set`.

### Reference

| Member | Signature |
| --- | --- |
| Constructor | `Pair(L left, R right)` |
| Getter | `L getLeft()` / `R getRight()` |
| Setter | `void setLeft(L)` / `void setRight(R)` |

---

## JSONUtils

`JSONUtils` is a thin static helper for reading a JSON object from a URL. It is what `PluginUpdater` uses under the hood, but it is public and usable on its own. It depends on the JSON-P API (`javax.json`), which PowerLib bundles.

```java
import it.mycraft.powerlib.common.utils.JSONUtils;
import javax.json.JsonObject;

if (JSONUtils.isValidJSON("https://api.github.com/repos/AlbeMiglio/PowerLib/releases/latest")) {
    JsonObject release = JSONUtils.getJSON("https://api.github.com/repos/AlbeMiglio/PowerLib/releases/latest");
    String tag = release.getString("tag_name");
}
```

- `getJSON(String)` opens the URL, parses the top-level JSON **object**, and returns it — or `null` if the URL could not be read. It only parses an object; a top-level array or scalar is not supported.
- `isValidJSON(String)` returns `true` if the URL could be read end-to-end without an I/O error. It is a reachability/read check, **not** a strict JSON validator — it does not guarantee the body parses as a JSON object.

Both methods perform **blocking network I/O.** Never call them on the server's main thread; run them from the [scheduler](https://github.com/AlbeMiglio/PowerLib/wiki)'s async path. Always null-check the result of `getJSON`.

### Reference

| Member | Signature | Returns |
| --- | --- | --- |
| Fetch | `static JsonObject getJSON(String url)` | Parsed object, or `null` on I/O error. |
| Probe | `static boolean isValidJSON(String url)` | `true` if the URL read without error. |

---

## ServerAPI

`ServerAPI` (in `common`) detects which platform your code is running on by probing for platform-specific classes. The result is resolved once at class-load time.

```java
import it.mycraft.powerlib.common.utils.ServerAPI;
import it.mycraft.powerlib.common.utils.ServerType;

if (ServerAPI.getType() == ServerType.BUKKIT) {
    // Bukkit/Spigot/Paper-only code path
}
```

`getType()` returns one of `BUKKIT`, `BUNGEECORD`, `VELOCITY`, or `OTHER`. The individual probes are also public if you need a finer check — note `isUsingBungee()` can return `true` on Velocity (compatibility shims expose the Bungee API), which is why `getType()` uses the stricter `isStrictlyUsingBungee()`. Prefer `getType()` for the common case.

| Member | Returns |
| --- | --- |
| `static ServerType getType()` | Detected platform (`BUKKIT` / `BUNGEECORD` / `VELOCITY` / `OTHER`). |
| `static boolean isUsingBukkit()` | Bukkit API present. |
| `static boolean isStrictlyUsingBungee()` | Running on a real BungeeCord proxy. |
| `static boolean isStrictlyUsingVelocity()` | Running on a real Velocity proxy. |

---

## ReflectionAPI

`ReflectionAPI` (Bukkit module only) bundles cross-version reflection helpers. For most consumers the useful, safe-to-call part is **server version detection** — the NMS/OBC class lookups and packet sending are escape hatches for legacy versions and are inherently fragile, so reach for them only if you actually need pre-1.17 packet work.

The version fields are resolved once at class-load and were hardened for the 1.20.5+ package split (where CraftBukkit stopped relocating its package), so they are reliable across modern server builds:

```java
import it.mycraft.powerlib.bukkit.reflection.ReflectionAPI;

int minor = ReflectionAPI.getNumericalVersion(); // 21 on 1.21.x, 20 on 1.20.x, ...

if (minor >= 17) {
    // modern API path
}

String legacyPackage = ReflectionAPI.getVersion(); // "v1_16_R3" on legacy, null on 1.17+/1.20.5+
```

- `getNumericalVersion()` returns the **minor** Minecraft version as an `int` (e.g. `21` for `1.21.x`), parsed from `Bukkit.getBukkitVersion()`. This is the recommended way to branch on server version. Returns `0` if it cannot be parsed.
- `getVersion()` returns the legacy CraftBukkit package segment (e.g. `"v1_16_R3"`), or **`null`** on 1.17+ and 1.20.5+ where the server package is no longer versioned. Treat `null` as "modern server" and null-check before using it to build a class path.

The `getNMSClass` / `getOBCClass` / `getClass` / `getBukkitClass` lookups and `sendTitle` / `sendPacket` are public but version-sensitive; on a missing class they log to the console and return `null` rather than throwing. Use the platform's own title API on modern servers — `ReflectionAPI.sendTitle` already delegates to `player.sendTitle(...)` above 1.16.

### Reference (version detection — the safe part)

| Member | Signature | Notes |
| --- | --- | --- |
| Numeric version | `static int getNumericalVersion()` | Minor MC version, e.g. `21`. `0` if unparseable. Use this to branch. |
| Legacy package | `static String getVersion()` | e.g. `"v1_16_R3"`, or `null` on 1.17+/1.20.5+. |

---

## PluginUpdater

`PluginUpdater` checks whether a newer release of your plugin is available from **GitHub**, **SpigotMC** (via the Spiget API), or a **custom JSON endpoint**. There is one class per platform under `it.mycraft.powerlib.<platform>.updater`; they share the same fluent API. The only difference is how each learns your *current* version:

- **Bukkit** and **Bungee** — constructed with your `Plugin`; the current version is read from its description automatically.
- **Velocity** — constructed with the current version **string** (Velocity has no `Plugin#getDescription()` equivalent here), or no-arg plus `setPluginVersion(...)`.

Configure a source with one of the `set*URL` methods (they return `this`, so they chain), then call `needsUpdate()`.

> `needsUpdate()` performs **blocking network I/O** via `JSONUtils`. Run it off the main thread (async scheduler / proxy executor), never in `onEnable` synchronously.

### Bukkit

```java
import it.mycraft.powerlib.bukkit.updater.PluginUpdater;

PluginUpdater updater = new PluginUpdater(this) // 'this' is your JavaPlugin
        .setGitHubURL("AlbeMiglio", "PowerLib");

if (updater.needsUpdate()) {
    getLogger().info("A new version is available: " + updater.getLatestVersion());
}
```

### Bungee

```java
import it.mycraft.powerlib.bungee.updater.PluginUpdater;

PluginUpdater updater = new PluginUpdater(this) // 'this' is your bungee Plugin
        .setSpigotURL(12345); // SpigotMC resource id

if (updater.needsUpdate()) {
    getLogger().info("Update available: " + updater.getLatestVersion());
}
```

### Velocity

```java
import it.mycraft.powerlib.velocity.updater.PluginUpdater;

// Pass your current version string (e.g. injected from @Plugin metadata)
PluginUpdater updater = new PluginUpdater("1.0.0")
        .setGitHubURL("AlbeMiglio", "PowerLib");

if (updater.needsUpdate()) {
    logger.info("Update available: " + updater.getLatestVersion());
}
```

### Custom endpoint

If you host your own version file, point the updater at it and name the JSON field holding the version string:

```java
updater.setCustomURL("https://example.com/myplugin/version.json", "version");
```

### Behaviour notes

- `needsUpdate()` returns `true` only when the fetched version string **differs** from your current one. It is a string inequality, not a semantic-version comparison — keep your version strings consistent across releases (and mind that GitHub tags are often prefixed, e.g. `v1.0.0`).
- It returns `false` on any error: unreachable URL, unreadable JSON, or the configured field missing.
- After a successful check, `getLatestVersion()` holds the remote version, and for SpigotMC sources `getSpigotVersionId()` holds the resolved version id.

### Reference

| Member | Signature | Notes |
| --- | --- | --- |
| Constructor (Bukkit/Bungee) | `PluginUpdater(Plugin plugin)` | Current version read from the plugin description. |
| Constructor (Velocity) | `PluginUpdater(String pluginVersion)` / `PluginUpdater()` | Pass the current version, or set it later. |
| Source: GitHub | `PluginUpdater setGitHubURL(String user, String repo)` | Latest release tag (`tag_name`). |
| Source: SpigotMC | `PluginUpdater setSpigotURL(int \| String resourceId)` | Latest version via Spiget (`name`). |
| Source: custom | `PluginUpdater setCustomURL(String url, String field)` | Read `field` from your own JSON. |
| Check | `boolean needsUpdate()` | `true` if remote version differs; `false` on error. Blocking. |
| Result | `String getLatestVersion()` | Remote version after a check. |
| Result | `long getSpigotVersionId()` | Spiget version id (SpigotMC source only). |
| Velocity only | `void setPluginVersion(String)` / `String getPluginVersion()` | Current version when using the no-arg constructor. |

---

See also: [Getting Started](Getting-Started) for setup and the dependency coordinates.
