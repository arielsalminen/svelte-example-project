<script lang="ts">
  // Import Elena button class (registers the web component)
  import "@elenajs/components/dist/button.js";
  // Import Elena button styles
  import "@elenajs/components/dist/button.css";
  // Import Elena stack class (registers the web component)
  import "@elenajs/components/dist/stack.js";
  // Import Elena stack styles
  import "@elenajs/components/dist/stack.css";

  let count = $state(0);

  const variants = ["default", "primary", "danger"] as const;
  let variant = $state<(typeof variants)[number]>("default");

  function cycleVariant() {
    const next = variants[(variants.indexOf(variant) + 1) % variants.length];
    variant = next;
  }
</script>

<div class="app">
  <h1>Elena + Svelte</h1>
  <p>Demonstrating Elena web components in Svelte</p>

  <section>
    <h2>Variants</h2>
    <elena-stack direction="row">
      <elena-button variant="default">Default</elena-button>
      <elena-button variant="primary">Primary</elena-button>
      <elena-button variant="danger">Danger</elena-button>
    </elena-stack>
  </section>

  <section>
    <h2>Interactive: Counter</h2>
    <p>Count: {count}</p>
    <elena-stack direction="row">
      <elena-button variant="primary" onclick={() => count++}>Increment</elena-button>
      <elena-button variant="danger" onclick={() => (count = 0)}>Reset</elena-button>
    </elena-stack>
  </section>

  <section>
    <h2>Dynamic Variant</h2>
    <elena-stack direction="column">
      <elena-button
        {variant}
        onclick={cycleVariant}
        text={`Click to cycle variant (current: ${variant})`}
      ></elena-button>
      <elena-button {variant} onclick={cycleVariant} text={variant}></elena-button>
      <p>Current: {variant}</p>
    </elena-stack>
  </section>
</div>

<style>
  .app {
    max-inline-size: 600px;
    margin: 0 auto;
    padding: 2rem;
    font-family: sans-serif;
  }

  section {
    margin-block: 2rem;
  }

  section h2 {
    margin-block-end: 0.5rem;
  }
</style>
