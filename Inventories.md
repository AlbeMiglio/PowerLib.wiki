# Inventories

PowerLib ships two GUI builders for the Bukkit platform:

| Builder | Use it for |
| --- | --- |
| [`InventoryBuilder`](#inventorybuilder) | A single, static chest menu: rows, title, items, borders, fillers. |
| [`PagedInventoryBuilder`](#pagedinventorybuilder) | A multi-page menu over a `List<ItemStack>`, with built-in prev/next navigation and per-slot click handling. |

Both produce ordinary Bukkit `Inventory` objects and slot the items with `ItemStack`s — so everything you build with the [Items](Items) `ItemBuilder` drops straight in.

> **Platform:** Bukkit / Spigot / Paper only. These classes live in `powerlib-bukkit` (package `it.mycraft.powerlib.bukkit.inventory`) and are **not** available on the Bungee or Velocity modules. Proxies have no inventory API.

---

## InventoryBuilder

`InventoryBuilder` is a fluent builder for chest inventories. You configure rows, a title, items by slot, and optional fill patterns, then call `build()` to get an `Inventory` (or `open(player)` to build and show it in one step).

### A simple menu

```java
import it.mycraft.powerlib.bukkit.inventory.InventoryBuilder;
import it.mycraft.powerlib.bukkit.item.ItemBuilder;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

public void openMenu(Player player) {
    ItemStack pane = new ItemBuilder()
            .setMaterial(Material.GRAY_STAINED_GLASS_PANE)
            .setName(" ")
            .build();

    ItemStack sword = new ItemBuilder()
            .setMaterial(Material.DIAMOND_SWORD)
            .setName("&bShop &7- &fSword")
            .setLore("&7Price: &a100 coins")
            .setGlowing(true)
            .build();

    new InventoryBuilder()
            .setRows(3)                 // 3 rows = 27 slots
            .setTitle("&8Shop")         // colour codes are translated for you
            .fillBorder(pane)           // outline the menu with the pane
            .setItem(13, sword)         // centre slot of a 3-row menu
            .open(player);              // builds and opens in one call
}
```

`setTitle` runs the title through PowerLib's `ColorAPI`, so `&`/hex colour codes work without any extra step. Slots are zero-based: row `r`, column `c` is slot `r * 9 + c`.

### Building vs. opening

`build()` returns a fresh `Inventory` assembled from the values you configured. `open(player)` is a convenience that calls `build()` internally and shows the result:

```java
InventoryBuilder builder = new InventoryBuilder()
        .setRows(1)
        .setTitle("&8Confirm")
        .setItem(0, confirmItem);

Inventory inv = builder.build();   // get the Inventory yourself...
player.openInventory(inv);         // ...and open it however you like
```

**`build()` is repeatable and non-destructive.** The builder keeps your configuration (it does not consume it), so you may call `build()` more than once and each call returns a new, fully-populated inventory — handy when you reopen the same menu for several players. Configuration applied during `build()` follows a fixed order: full-inventory fill → border fill → chess border → per-slot `setItem`. Because `setItem` is applied last, an explicit item always wins over a fill underneath it.

### Placeholders in the title

The same `addPlaceHolder` you know from [Messages](Messages) and [Items](Items) works on the title. Replacement is literal, so regex metacharacters in the placeholder token are safe:

```java
new InventoryBuilder()
        .setRows(1)
        .setTitle("&8Coins: {count}")
        .addPlaceHolder("{count}", player.getStatistic(/* ... */))
        .open(player);
```

### InventoryBuilder reference

| Method | Effect |
| --- | --- |
| `setRows(int rows)` | Sets the height in rows; the inventory size becomes `rows * 9`. |
| `setTitle(String title)` | Sets the title (passed through `ColorAPI`, so colour/hex codes are translated). |
| `setHolder(InventoryHolder holder)` | Sets the `InventoryHolder` the inventory is created with (default `null`). |
| `setItem(Integer slot, ItemStack item)` | Places an item at a zero-based slot. Applied after fills, so it overrides them. |
| `fillRow(Integer row, ItemStack item)` | Fills an entire row (1-based row index). |
| `fillColumn(Integer column, ItemStack item)` | Fills an entire column (1-based column index). |
| `fillBorder(ItemStack item)` | Fills the outer border (top/bottom rows and left/right columns). |
| `fillChessBorder(ItemStack a, ItemStack b)` | Fills the border alternating between two items, chessboard-style. |
| `fillInventory(ItemStack item)` | Fills every slot. Use it as a background, then `setItem` the content on top. |
| `addPlaceHolder(String placeholder, Object value)` | Literally replaces a token in the title with a value. |
| `build()` | Builds and returns a new `Inventory`. Repeatable; does not clear configuration. |
| `open(Player player)` | Calls `build()` and opens the result for the player. |

> `InventoryBuilder` builds the inventory's **contents** — it does not handle clicks. To react to clicks in an `InventoryBuilder` menu, register your own `InventoryClickEvent` listener (commonly keyed on the menu title or a custom `InventoryHolder` set via `setHolder`). If you want click handling and pagination handled for you, use `PagedInventoryBuilder` below.

---

## PagedInventoryBuilder

`PagedInventoryBuilder` turns a `List<ItemStack>` into a paginated menu. The **last row is reserved for navigation**; the remaining `(rows - 1) * 9` slots hold one page of content. It tracks the open page per player, cancels clicks inside the menu, runs your per-slot handlers, and fires a callback on page change.

Unlike `InventoryBuilder`, this builder is created through a static factory and is opened directly — there is no separate `build()` step.

### A full paginated menu

```java
import it.mycraft.powerlib.bukkit.inventory.NavigationLayout;
import it.mycraft.powerlib.bukkit.inventory.PagedInventoryBuilder;
import it.mycraft.powerlib.bukkit.item.ItemBuilder;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

import java.util.ArrayList;
import java.util.List;

public void openWarpList(Player player, List<String> warpNames) {
    // 1. The backing data, as raw ItemStacks.
    List<ItemStack> warps = new ArrayList<>();
    for (String name : warpNames) {
        warps.add(new ItemBuilder()
                .setMaterial(Material.ENDER_PEARL)
                .setName("&b" + name)
                .build());
    }

    // 2. Navigation buttons live in the reserved bottom row.
    ItemStack prev = new ItemBuilder().setMaterial(Material.ARROW).setName("&e« Previous").build();
    ItemStack next = new ItemBuilder().setMaterial(Material.ARROW).setName("&eNext »").build();
    ItemStack edge = new ItemBuilder().setMaterial(Material.BLACK_STAINED_GLASS_PANE).setName(" ").build();

    NavigationLayout nav = NavigationLayout.bottomRow(6); // prev = bottom-left, next = bottom-right

    PagedInventoryBuilder.create(6, "&8Warps")
            .items(warps)
            // 3. renderer: decorate each item as it is placed. idx = index in the full list.
            .renderer((item, idx) -> new ItemBuilder().clone(item)
                    .setLore("&7Warp #" + (idx + 1), "&aClick to teleport")
                    .build())
            .navigation(nav)
            // 4. Put the actual button items into the nav slots.
            .onClick(nav.getPrevSlot(), (p, e) -> e.getInventory().setItem(nav.getPrevSlot(), prev))
            .onClick(nav.getNextSlot(), (p, e) -> e.getInventory().setItem(nav.getNextSlot(), next))
            // 5. A content-slot click: teleport, using the slot to resolve the page item.
            .onClick(0, (p, e) -> {
                ItemStack clicked = e.getCurrentItem();
                if (clicked != null) p.sendMessage("You picked " + clicked.getItemMeta().getDisplayName());
            })
            // 6. Re-paint nav + leftover slots whenever the page turns.
            .onPageChange((p, page) -> p.sendMessage("§7Page " + (page + 1)))
            .filler(edge) // shown in empty content slots on the last page
            .open(player);
}
```

How the pieces fit together:

- **`items(List<ItemStack>)`** is the full dataset. PowerLib copies the list defensively, so later mutations to your list do not leak into the open menu.
- **`renderer(BiFunction<ItemStack, Integer, ItemStack>)`** is called for every item placed on the current page. It receives the source item and its index *in the full list* (not the page slot) and returns the visual to display. Use it to add lore, counters, or selection highlights without mutating your backing data. If you omit it, the source item is shown as-is.
- **`filler(ItemStack)`** fills the content slots that have no item on the final page. Navigation slots are part of the reserved bottom row and are not touched by the filler.
- **`onClick(int slot, BiConsumer<Player, InventoryClickEvent>)`** registers a handler for one raw slot. The menu cancels the click for you before the handler runs, so items are never picked up. Because handlers are keyed by slot, a content-slot handler fires for whatever item currently sits there — read `event.getCurrentItem()` to know what the player clicked.
- **`onPageChange(BiConsumer<Player, Integer>)`** fires after the page index changes (the argument is the new zero-based page). The previous/next buttons themselves are drawn by your `onClick` handlers on the nav slots — re-assert them here if you want them to survive every redraw.

### Navigation: the reserved bottom row

A `NavigationLayout` is just a pair of slots: where the **previous** button lives and where the **next** button lives. The paged menu watches those two slots and turns the page when they are clicked; everything else in the bottom row is yours to fill.

`NavigationLayout` reference:

| Factory | Prev slot | Next slot | Notes |
| --- | --- | --- | --- |
| `NavigationLayout.bottomRow(int rows)` | `rows * 9 - 9` (bottom-left) | `rows * 9 - 1` (bottom-right) | The conventional layout: arrows in the two bottom corners. |
| `NavigationLayout.custom(int prev, int next)` | `prev` | `next` | Put the controls on any two slots you like. |

| Accessor | Returns |
| --- | --- |
| `getPrevSlot()` | The slot index bound to "previous page". |
| `getNextSlot()` | The slot index bound to "next page". |

If you never call `navigation(...)`, the menu defaults to `NavigationLayout.bottomRow(rows)` for the number of rows you created it with.

### Opening, and the listener you must register

`create(rows, title)` validates `rows` (it must be **2–6**; fewer than 2 leaves no room for both content and navigation) and `open(player)` builds the inventory, registers the player's page state, renders page 0, and shows it.

```java
PagedInventoryBuilder.create(6, "&8Warps")
        .items(warps)
        .open(player); // renders page 0 and opens
```

> **Registration is required — clicks and pagination will not work without it.** The paged menu's click/pagination logic lives in an event listener (`PagedInventoryListener`) that PowerLib does **not** auto-register. Register one instance once, from your plugin's `onEnable()`, alongside `PowerLib.inject(this)`:
>
> ```java
> import it.mycraft.powerlib.bukkit.PowerLib;
> import it.mycraft.powerlib.bukkit.inventory.internal.PagedInventoryListener;
> import org.bukkit.Bukkit;
> import org.bukkit.plugin.java.JavaPlugin;
>
> public final class MyPlugin extends JavaPlugin {
>     @Override
>     public void onEnable() {
>         PowerLib.inject(this);
>         Bukkit.getPluginManager().registerEvents(new PagedInventoryListener(), this);
>     }
> }
> ```
>
> The listener keys open menus by player UUID and self-cleans on `InventoryCloseEvent`, so a single registered instance serves every paged menu your plugin opens. Without it, the menu still displays but the bottom-row arrows do nothing and your `onClick` handlers never fire.

---

## powerlib-components / ComponentBuilder

`ComponentBuilder` is an **optional** helper for the item *DataComponents* that Mojang introduced in the 1.20.5 item-format rewrite (unbreakable, custom model data, food, tool rules, glint override, …). It exposes them as fluent setters and applies them either to an [`ItemBuilder`](Items) or directly to an `ItemStack`.

> **Module:** add `it.mycraft:powerlib-components` (it pulls in `powerlib-bukkit` transitively). See [Getting Started](Getting-Started#optional-modules) for the dependency block.

### When to use it

Reach for `ComponentBuilder` when you want the newer component-backed properties without hand-writing the `ItemMeta` calls each time, and you want them to compose cleanly with an `ItemBuilder` pipeline. For the everyday material/name/lore/amount/glow path, plain [`ItemBuilder`](Items) is enough — `ComponentBuilder` is specifically for the 1.20.5+ component surface.

### Applying to an ItemBuilder

`applyTo(ItemBuilder)` schedules the component edits as an extra build step (via `ItemBuilder#addBuildStep`), so they run when the item is finally built and layer on top of everything else you configured:

```java
import it.mycraft.powerlib.components.ComponentBuilder;
import it.mycraft.powerlib.bukkit.item.ItemBuilder;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

ItemBuilder pick = new ItemBuilder()
        .setMaterial(Material.DIAMOND_PICKAXE)
        .setName("&bMythril Pick");

ComponentBuilder.create()
        .unbreakable(true)
        .customModelData(42)
        .toolDamagePerBlock(0)      // never loses durability per block mined
        .enchantmentGlintOverride(true)
        .applyTo(pick);             // queued as a build step on the ItemBuilder

ItemStack result = pick.build();    // components applied here, during build()
```

### Applying to an existing ItemStack

`applyTo(ItemStack)` edits an item you already have, in place:

```java
ItemStack apple = new ItemStack(Material.GOLDEN_APPLE);

ComponentBuilder.create()
        .food(8, 9.6f, true)        // nutrition, saturation, can-always-eat
        .applyTo(apple);            // ItemMeta read, mutated, and set back immediately
```

### ComponentBuilder reference

| Method | Component set |
| --- | --- |
| `create()` | Static factory for a new builder. |
| `unbreakable(boolean enabled)` | Marks the item unbreakable. |
| `enchantmentGlintOverride(boolean enabled)` | Forces the enchant glint on/off independent of enchantments. |
| `customModelData(int data)` | Sets the custom model data value. |
| `food(int nutrition, float saturation, boolean canAlwaysEat)` | Configures the food component. |
| `toolDamagePerBlock(int damage)` | Sets the tool's durability cost per block mined. |
| `applyTo(ItemBuilder builder)` | Queues the edits as a build step on the builder (applied on `build()`). |
| `applyTo(ItemStack stack)` | Applies the edits to the stack's meta immediately, in place. |

### Runtime requirement: Minecraft 1.20.5+

These setters call `ItemMeta` / component methods that **only exist on the 1.20.5+ API**. Method resolution in the JVM is lazy, so code using `ComponentBuilder` **compiles and links fine on any server** — the failure is deferred to the moment you actually apply it:

- `applyTo(ItemStack)` resolves the component methods on the first call → on a pre-1.20.5 server it throws `NoSuchMethodError` there.
- `applyTo(ItemBuilder)` defers even further: the edits run inside `ItemBuilder#build()`, so the `NoSuchMethodError` surfaces at **build time**, not when you call `applyTo`.

Gate it by server version if you support older servers:

```java
ComponentBuilder cb = ComponentBuilder.create().unbreakable(true).customModelData(42);
if (/* server is 1.20.5+ */ supportsComponents()) {
    cb.applyTo(item);
}
```

> **Platform note:** `ComponentBuilder` is Bukkit/Paper-only (it operates on `ItemStack`/`ItemMeta`) and additionally requires the server to run **Minecraft 1.20.5 or newer**. The base `powerlib-bukkit` module compiles against paper-api 1.20.4; the component setters target the newer item format and are the one place in the inventory/item API where the runtime floor is 1.20.5.

---

## See also

- [Items](Items) — building the `ItemStack`s these menus display.
- [Getting Started](Getting-Started) — modules, dependency scopes, and the `PowerLib.inject(this)` bootstrap.
- [Messages](Messages) — the `addPlaceHolder` convention shared with titles and items.
