<!--
@component
Note.svelte — Editor's note block (simple outlined callout)

USAGE EXAMPLE:
<Note>
  This story was updated at 3:00 p.m. to correct the spelling of a name.
</Note>
-->
<script>
  // Keep prop pattern consistent with other components in this repo
  let {
    title = "Editor's note",
    children,
  } = $props();
</script>

{#if children}
  <aside class="editor-note" role="note" aria-label={title}>
    <div class="note-inner">
      <div class="note-title">{title}</div>
      <div class="note-body">{@render children()}</div>
    </div>
  </aside>
{/if}

<style lang="scss">
  @use '../styles' as *;

  .editor-note {
    margin: var(--spacing-md) 0;
    padding: var(--spacing-sm);
    border: var(--border-width-thin) solid var(--color-border); /* outline */
    background: color-mix(in srgb, var(--color-light-gray) 96%, var(--color-white) 4%);
  }

  .note-inner {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-xs);
  }

  .note-title {
    font-family: var(--font-sans);
    font-size: var(--font-size-sm);
    font-weight: 700;
    color: var(--color-accent);
    text-transform: uppercase;
    letter-spacing: 0.04em;
  }

  .note-body {
    font-size: var(--font-size-base);
    color: var(--color-text);
    line-height: 1.6;
  }

  /* Ensure paragraphs inside the note are spaced neatly */
  .editor-note :global(p) {
    margin-bottom: var(--spacing-xs);
  }

  .editor-note :global(p:last-child) {
    margin-bottom: 0;
  }

  @include tablet {
    .editor-note {
      padding: calc(var(--spacing-sm) + 0.25rem);
    }
  }
</style>
