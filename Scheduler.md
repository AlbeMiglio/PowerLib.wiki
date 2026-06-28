## Scheduler

PowerLib ships a single scheduling API that behaves the same on **Bukkit/Spigot/Paper**, **Folia**, **BungeeCord** and **Velocity**. You write your scheduling code once against `PowerScheduler` and it runs on whichever platform your plugin is loaded on, with the platform-specific quirks (Folia region threading, proxies having no main thread) handled for you.

The API lives in the `powerlib-common` module, so the same imports compile against every platform:

```java
import it.mycraft.powerlib.common.scheduler.PowerScheduler;
import it.mycraft.powerlib.common.scheduler.Schedulers;
import it.mycraft.powerlib.common.scheduler.Task;
```

### Key facts

- **Time is in Minecraft ticks.** `20 ticks = 1 second`. Delays and periods are always ticks; the proxy implementations convert them to milliseconds internally (`1 tick = 50 ms`).
- **You obtain the scheduler from `Schedulers.get()`.** It is resolved once via the JDK `ServiceLoader`: the platform module (bukkit/bungee/velocity) registers its implementation through `META-INF/services`, so you never construct one yourself.
- **Synchronous vs. asynchronous.** `run*` methods are "synchronous" (main thread on Bukkit, global region on Folia, platform thread on proxies). `async*` methods always run off the main thread.
- **Every scheduled call returns a `Task`** you can cancel from any platform.

### Obtaining the scheduler

```java
PowerScheduler scheduler = Schedulers.get();
```

`Schedulers.get()` returns `null` if no platform implementation is on the classpath (for example, in a plain unit test with only `powerlib-common`). In real plugin code it is always present, but if you guard library code that may run headless:

```java
PowerScheduler scheduler = Schedulers.get();
if (scheduler == null) {
    // No PowerLib platform on the classpath; fall back or bail out.
    return;
}
```

---

## Synchronous methods

These run on the server's main game thread on Bukkit, and on the global region scheduler on Folia. Use them whenever you touch the world, entities, inventories, or any other non-thread-safe server state.

### `run(Runnable)` — run as soon as possible

```java
Schedulers.get().run(() -> {
    Bukkit.broadcastMessage("Server tick says hi");
});
```

### `runLater(Runnable, long delayTicks)` — run once after a delay

`delayTicks` is the delay before the single execution, in ticks.

```java
// Kick off a countdown step 5 seconds (100 ticks) from now.
Schedulers.get().runLater(() -> {
    Bukkit.broadcastMessage("Event starting now!");
}, 100L);
```

### `runTimer(Runnable, long delayTicks, long periodTicks)` — repeating task

`delayTicks` is the wait before the first run; `periodTicks` is the interval between runs.

```java
// First run after 1 second, then every 1 second (a 10-second countdown).
Task countdown = Schedulers.get().runTimer(new Runnable() {
    int secondsLeft = 10;

    @Override
    public void run() {
        if (secondsLeft <= 0) {
            Bukkit.broadcastMessage("Go!");
            return;
        }
        Bukkit.broadcastMessage("Starting in " + secondsLeft + "s");
        secondsLeft--;
    }
}, 20L, 20L);
```

Cancelling the returned `Task` is how you stop a repeating timer — see [Cancelling tasks](#cancelling-tasks).

---

## Asynchronous methods

These always run off the main thread. Use them for blocking work — HTTP calls, database queries, file I/O — that must never stall the game loop. **Never touch the Bukkit API (worlds, entities, inventories) from inside an async task**; hop back with `run(...)` first.

### `async(Runnable)` — run off-thread as soon as possible

```java
Schedulers.get().async(() -> {
    String payload = httpClient.get("https://api.example.com/stats");
    cache.store(payload);
});
```

### `asyncLater(Runnable, long delayTicks)` — run off-thread after a delay

```java
// Retry an upload 3 seconds (60 ticks) later, off the main thread.
Schedulers.get().asyncLater(() -> uploader.retry(), 60L);
```

### `asyncTimer(Runnable, long delayTicks, long periodTicks)` — repeating off-thread task

```java
// Poll an external service every 30 seconds, starting after 5 seconds.
Task poller = Schedulers.get().asyncTimer(() -> {
    Stats stats = remote.fetchStats();
    statsCache.update(stats);
}, 100L, 600L);
```

### The async → sync hop

The common pattern: do the heavy work off-thread, then apply the result on the main thread.

```java
PowerScheduler scheduler = Schedulers.get();

scheduler.async(() -> {
    int balance = database.loadBalance(player.getUniqueId());   // blocking, off-thread

    scheduler.run(() -> {
        player.sendMessage("Your balance is " + balance);       // back on the main thread
    });
});
```

---

## `supplyAsync` — async work as a `CompletableFuture`

When you want a value back from off-thread work, `supplyAsync` runs a `Supplier<T>` asynchronously and hands you a `CompletableFuture<T>`. If the supplier throws, the future completes exceptionally instead.

```java
import java.util.concurrent.CompletableFuture;

CompletableFuture<Integer> future = Schedulers.get().supplyAsync(() ->
    database.loadBalance(player.getUniqueId())   // runs off the main thread
);
```

Chain the result back onto the main thread so it is safe to touch the server API:

```java
PowerScheduler scheduler = Schedulers.get();

scheduler.supplyAsync(() -> database.loadBalance(player.getUniqueId()))
    .thenAccept(balance -> scheduler.run(() ->
        player.sendMessage("Balance: " + balance)
    ))
    .exceptionally(ex -> {
        scheduler.run(() -> player.sendMessage("Could not load your balance."));
        return null;
    });
```

`supplyAsync` is a default method built on top of `async(...)`, so it follows the same threading rules: the supplier never runs on the main thread.

---

## Cancelling tasks

Every scheduling call returns a `Task`. It has exactly two methods:

| Method | Description |
| ------ | ----------- |
| `void cancel()` | Cancels the task so it will not run again. Idempotent — calling it twice is safe. |
| `boolean isCancelled()` | Returns `true` once the task has been cancelled. |

`cancel()` is the standard way to stop a repeating `runTimer` / `asyncTimer`, and it also works on a pending `runLater` / `asyncLater` that has not fired yet.

```java
PowerScheduler scheduler = Schedulers.get();

// Repeating broadcast every 5 seconds.
Task broadcaster = scheduler.runTimer(
    () -> Bukkit.broadcastMessage("Vote for us at example.com!"),
    0L, 100L
);

// ...later, e.g. when the event ends:
if (!broadcaster.isCancelled()) {
    broadcaster.cancel();
}
```

A task can cancel itself from inside its own body — handy for "run until a condition is met" loops:

```java
PowerScheduler scheduler = Schedulers.get();

Task[] holder = new Task[1];
holder[0] = scheduler.runTimer(() -> {
    if (arena.isEmpty()) {
        arena.reset();
        holder[0].cancel();   // stop repeating once the arena is empty
    }
}, 20L, 20L);
```

---

## Folia awareness (Bukkit/Paper)

On the Bukkit platform, PowerLib detects **Folia** at startup by checking for `io.papermc.paper.threadedregions.RegionizedServer`. The choice is made once and cached:

- **On Folia**, synchronous methods route through the **global region scheduler** (`GlobalRegionScheduler`) and async methods through the **async scheduler** (`AsyncScheduler`). Tick-based async delays are converted to milliseconds for Folia's time-unit API.
- **Everywhere else** (Spigot, Paper without regionised threading) the same calls go through the classic `Bukkit.getScheduler()`.

This is fully automatic — the same `Schedulers.get().run(...)` call works on both, no Folia-specific code in your plugin.

> [!IMPORTANT]
> **Region threading caveat.** On Folia the "synchronous" methods run on the **global region thread**, *not* on a thread that owns any particular chunk or entity. The global region is the correct place for server-wide logic, but Folia does not let you freely mutate an arbitrary entity or block from there — that work belongs to the region that owns it. PowerLib's unified API intentionally covers the common case (global, server-wide tasks); if you need to schedule against a *specific* entity's or region's thread on Folia, use Paper's `EntityScheduler` / `RegionScheduler` directly. On non-Folia servers this distinction does not exist and the global path behaves exactly like the classic main thread.

> [!NOTE]
> On Folia, delays and periods of `0` are clamped to a minimum of `1` tick, because the region schedulers reject non-positive values. A `runLater(task, 0)` therefore behaves like `runLater(task, 1)` on Folia.

---

## Platform differences

| Behaviour | Bukkit / Paper | Folia | BungeeCord | Velocity |
| --------- | -------------- | ----- | ---------- | -------- |
| Has a main game thread | Yes | Yes (per-region) | No | No |
| `run` / `runLater` / `runTimer` execute on | Main thread | Global region scheduler | Proxy thread (async) | Proxy thread (async) |
| `async*` execute on | Async pool | `AsyncScheduler` | Same as `run*` | Same as `run*` |
| `run` vs. `async` differ? | Yes | Yes | **No** — sync == async | **No** — sync == async |
| Time unit you pass | Ticks | Ticks | Ticks | Ticks |
| Internal conversion | Ticks (native) | Ticks; async delays → ms | Ticks → ms (`×50`) | Ticks → ms (`×50`) |

On the proxies there is **no game loop and no main thread**, so there is nothing for a "synchronous" task to be synchronised against. The proxy implementations therefore make `async`, `asyncLater` and `asyncTimer` behave identically to `run`, `runLater` and `runTimer` respectively. Your code stays portable: you can keep calling `run(...)` for "do this now" semantics on a proxy, and it just works.

Because you always pass **ticks**, a one-second delay is `20L` on every platform — PowerLib multiplies by `50` to get milliseconds on Bungee and Velocity for you.

---

## Method reference

`PowerScheduler` — obtained via `Schedulers.get()`:

| Method | Returns | Threading | Description |
| ------ | ------- | --------- | ----------- |
| `run(Runnable task)` | `Task` | sync | Run as soon as possible. |
| `runLater(Runnable task, long delayTicks)` | `Task` | sync | Run once after `delayTicks` ticks. |
| `runTimer(Runnable task, long delayTicks, long periodTicks)` | `Task` | sync | Run after `delayTicks`, then every `periodTicks`. |
| `async(Runnable task)` | `Task` | async | Run off the main thread as soon as possible. |
| `asyncLater(Runnable task, long delayTicks)` | `Task` | async | Run off-thread once after `delayTicks` ticks. |
| `asyncTimer(Runnable task, long delayTicks, long periodTicks)` | `Task` | async | Run off-thread after `delayTicks`, then every `periodTicks`. |
| `supplyAsync(Supplier<T> supplier)` | `CompletableFuture<T>` | async | Run a blocking computation off-thread; future completes with the result, or exceptionally if it throws. |

`Schedulers` (static accessor):

| Method | Returns | Description |
| ------ | ------- | ----------- |
| `Schedulers.get()` | `PowerScheduler` | The platform scheduler, resolved once via `ServiceLoader`; `null` if no platform module is on the classpath. |

`Task` (handle returned by every scheduling call):

| Method | Returns | Description |
| ------ | ------- | ----------- |
| `cancel()` | `void` | Cancel the task so it will not run again. Idempotent. |
| `isCancelled()` | `boolean` | `true` once the task has been cancelled. |

---

## See also

- [Cross-Server Messaging](Messaging) — send data between proxied servers; pairs naturally with `async`/`supplyAsync` for off-thread network work.
