<script lang="ts">
  // Cameraderie brand mark. The light or dark icon follows the app's `data-theme`
  // attribute (set in app.html / ThemeToggle), so no JS is needed to swap variants.
  import markLight from '$lib/assets/cameraderie-light.svg';
  import markDark from '$lib/assets/cameraderie-dark.svg';

  let { size = 28, label }: { size?: number; label?: string } = $props();
</script>

<img class="logo light" src={markLight} width={size} height={size} alt={label ?? ''} />
<img class="logo dark" src={markDark} width={size} height={size} alt={label ?? ''} />

<style>
  .logo {
    display: block;
    flex-shrink: 0;
  }
  .dark {
    display: none;
  }
  :global(:root[data-theme='dark']) .light {
    display: none;
  }
  :global(:root[data-theme='dark']) .dark {
    display: block;
  }
</style>
