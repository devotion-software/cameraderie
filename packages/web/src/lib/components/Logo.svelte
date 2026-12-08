<script lang="ts">
  // Cameraderie brand mark. Colours follow the app's `data-theme` attribute
  // (set in app.html / ThemeToggle), so no JS is needed to swap variants.
  let { size = 28, label }: { size?: number; label?: string } = $props();
</script>

<svg
  class="logo"
  width={size}
  height={size}
  viewBox="0 0 120 120"
  role={label ? 'img' : undefined}
  aria-label={label}
  aria-hidden={label ? undefined : 'true'}
>
  <rect class="bg" width="120" height="120" rx="28" />
  <circle class="ring" cx="60" cy="66" r="28" fill="none" stroke-width="8" />
  <path
    class="heart"
    transform="translate(45.3 20.4) scale(1.222)"
    d="M12 21C4 15.5 1 11 3 7C4.6 3.8 9 3.4 12 7C15 3.4 19.4 3.8 21 7C23 11 20 15.5 12 21Z"
    stroke-width="3.3"
    paint-order="stroke"
  />
  <circle class="lens" cx="60" cy="66" r="11" fill="none" stroke-width="5" />
  <circle class="dot" cx="60" cy="66" r="3.5" />
</svg>

<style>
  .logo {
    display: block;
    flex-shrink: 0;
    --logo-bg: #efe6fb;
    --logo-ring: #7a3fcc;
    --logo-heart: #e0445a;
    --logo-lens: #7a3fcc;
  }
  :global(:root[data-theme='dark']) .logo {
    --logo-bg: #1e1b2e;
    --logo-ring: #a675ec;
    --logo-heart: #ffffff;
    --logo-lens: #ffffff;
  }
  .bg {
    fill: var(--logo-bg);
  }
  .ring {
    stroke: var(--logo-ring);
  }
  .heart {
    fill: var(--logo-heart);
    stroke: var(--logo-bg);
  }
  .lens {
    stroke: var(--logo-lens);
  }
  .dot {
    fill: var(--logo-lens);
  }
</style>
