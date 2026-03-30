The `mitt.client` plugin creates a single, shared event bus for the Nuxt app using [the mitt library](https://github.com/developit/mitt). By registering it as a [plugin](https://nuxt.com/docs/4.x/directory-structure/app/plugins), the emitter becomes globally available through `useNuxtApp()`, so any component or composable can emit or listen for custom events without needing props, emits, or deep component wiring.

- Centralized communication — Components at any depth can talk to each other without prop drilling or event bubbling.
- Lightweight and fast — mitt is tiny and has no dependencies.
- Nuxt‑native integration — Using a plugin ensures one global instance and clean access via $emitter.
- Great for cross‑page or cross‑layout events — Perfect for notifications, global UI updates, or app‑wide state signals.

## Usage example

### Emit an event from any component or composable
```ts
<script setup>
const { $emitter } = useNuxtApp();

function saveItem() {
  // Perform your logic…
  $emitter.emit('item-saved', { id: 42, name: 'Example Item' });
}
</script>
```

### Listen for the event at a higher level (e.g., layout or App.vue)
```ts
<script setup>
import { onMounted, onBeforeUnmount } from 'vue';

const { $emitter } = useNuxtApp();

function handleItemSaved(payload) {
  console.log('Item saved:', payload);
}

onMounted(() => {
  $emitter.on('item-saved', handleItemSaved);
});

onBeforeUnmount(() => {
  $emitter.off('item-saved', handleItemSaved);
});
</script>
```