The `useEventBus` composable provides a layer of abstraction on top of the [`mitt.client` plugin](https://github.com/visitscotland/visitscotland-dot-com-frontend/wiki/mitt.client).

## Advantages

According to copilot…

### 1. Cleaner, more readable code

Instead of writing:
```ts
const { $eventBus } = useNuxtApp();
```
every time you need the event bus, we call:
```ts
const eventBus = useEventBus();
```
This keeps components and composables tidy and reduces boilerplate.

### 2. Centralized access to the global event bus

`useEventBus()` gives you a single, consistent way to access the shared mitt instance across your entire app.
This avoids repeating logic and ensures every part of the app uses the same event bus.

(NB - we draw a distinction here between the app at the product level and a separate event bus used internally by components from the UI library)

### 3. Easier refactoring and maintenance

If we ever change how the emitter is provided (e.g., namespacing, logging, wrapping, or replacing mitt), you only update the composable — not every component that uses it.

### 4. Works naturally with Nuxt’s auto‑imports

Nuxt automatically imports composables from /composables, so you can use:
```ts
const eventBus = useEventBus();
```
without any import statements, keeping the codebase clean and consistent.

### 5. Encourages a clear event‑driven architecture

By giving developers a simple, explicit API for emitting and listening, `useEventBus()` helps reinforce a predictable pattern for cross‑component communication.

This reduces coupling and makes event usage easier to document and reason about.

## Real‑world scenario: adding logging, analytics, or namespacing to all events

I asked copilot for a likely real-world scenario in which a single update in the composable would prevent the need for emitter updates in multiple components:

Imagine your app has grown, and you now have 20+ components emitting events through the global event bus:

```ts
const { $eventBus } = useNuxtApp();
$eventBus.emit('item-saved', payload);
$eventBus.emit('user-logged-in', user);
$eventBus.emit('cart-updated', cart);
```

Everything works — but then a new requirement arrives:

“We need to log all emitted events to an analytics service.”

Or:

“We need to namespace all events to avoid collisions with a third‑party module.”

Without a composable, you now have to update every single component that uses `$eventBus`:

- wrap the emitter
- rename events
- add logging
- add metadata
- or replace mitt entirely

That’s a tedious, error‑prone refactor.

### How useEventBus prevents that pain

If all components use:

```ts
const eventBus = useEventBus ();
eventBus.emit('item-saved', payload);
```

…then you only update one file: `/composables/useEventBus.ts`

```ts
export function useEventBus() {
  const { $eventBus } = useNuxtApp();

  return {
    emit(event, payload) {
      console.debug(`[event] ${event}`, payload);   // new logging
      $emitter.emit(`app:${event}`, payload);       // new namespacing
    },
    on: $eventBus.on,
    off: $eventBus.off
  };
}
```
Now:
    -Every event is automatically logged
    -Every event is automatically namespaced
    -No component code changes
    -No hunt‑and‑replace across the app
    -No risk of missing a component

The entire app benefits instantly from the new behavior.

## Why this matters in real projects

As your app evolves, you often need to:

- add analytics
- add debugging output
- add performance timing
- namespace events
- validate payloads
- migrate from mitt to another event system
- wrap events with metadata (timestamps, user IDs, etc.)

With `useEventBus`, all of that happens in one place, not dozens.