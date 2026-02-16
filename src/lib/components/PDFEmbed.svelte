<!--
@component
PDFEmbed.svelte — Responsive PDF / embed iframe component

Displays embeddable PDF/document viewers (Adobe InDesign, Scribd, PDF.js embeds, etc.)
API mirrors `Image.svelte` for caption/credit/size consistency.

USAGE EXAMPLES:
<PdfEmbed src="https://indd.adobe.com/embed/..." caption="Document title" size="large" />
or with an iframe string: <PdfEmbed embed="<iframe src=\"https://...\"></iframe>" />
-->
<script>
  import { base } from '$app/paths';

  let {
    src = '',               // URL for the embed iframe `src` (preferred)
    embed = '',             // optional: full iframe HTML string — we'll extract src from it
    title = 'Embedded document',
    caption = '',
    credit = '',
    size = 'full',          // 'full' | 'large' | 'medium' | 'small' (keeps parity with Image.svelte)
    width = null,           // optional numeric width for aspect calculation
    height = null,          // optional numeric height (px) for aspect calculation or explicit height
    border = true,          // show a 1px border by default (matches example)
    allowFullscreen = true, // propagate allowfullscreen
    loading = 'lazy'        // iframe loading attribute
  } = $props();

  // If `embed` (raw iframe HTML) is provided, extract its src attribute.
  if (embed && !src) {
    const m = String(embed).match(/src\s*=\s*['\"]([^'\"]+)['\"]/i);
    if (m) src = m[1];
  }

  // Normalize numeric height/width to numbers when provided as strings
  const numeric = v => (v == null ? null : Number(String(v).replace(/[^0-9.]/g, '')) || null);
  const numericWidth = numeric(width);
  const numericHeight = numeric(height);

  // Build an aspect-ratio value (e.g. "525/371") when both dims are available
  const aspectRatio = (numericWidth && numericHeight) ? `${numericWidth}/${numericHeight}` : '16/9';

  // Prepend base for local paths (same behavior as Image.svelte)
  const resolvedSrc = $derived(
    src && src.startsWith('/') && !src.startsWith('//')
      ? `${base}${src}`
      : src
  );
</script>

<figure class="pdf-figure" class:size-full={size === 'full'} class:size-large={size === 'large'} class:size-medium={size === 'medium'} class:size-small={size === 'small'} style="--embed-aspect: {aspectRatio};">
  {#if resolvedSrc}
    <div class="iframe-wrap" style="--embed-border: {border ? '1px solid #777' : 'none'};">
      <iframe
        class="embed"
        src={resolvedSrc}
        title={title}
        frameborder="0"
        loading={loading}
        {allowFullscreen}
        allow="fullscreen; encrypted-media"
        style={numericHeight ? `height:${numericHeight}px` : undefined}
      ></iframe>
    </div>

    <noscript class="pdf-noscript">
      <a href={resolvedSrc} target="_blank" rel="noopener noreferrer">Open embedded document (no script)</a>
    </noscript>

    {#if caption || credit}
      <figcaption class="caption-container">
        {#if caption}
          <span class="caption">{caption}</span>
        {/if}
        {#if credit}
          <span class="credit">{credit}</span>
        {/if}
      </figcaption>
    {/if}
  {:else}
    <!-- graceful fallback when no src provided -->
    <div class="empty-placeholder">No embed source provided.</div>
  {/if}
</figure>

<style lang="scss">
  @use '../styles' as *;

  .pdf-figure {
    margin: var(--spacing-md) 0;
    padding: 0;
  }

  /* size variants — keep parity with Image.svelte */
  .size-full { width: 100%; }
  .size-large { width: 100%; max-width: 720px; }
  .size-medium { width: 100%; max-width: 480px; }
  .size-small { width: 100%; max-width: 320px; }

  .iframe-wrap {
    width: 100%;
    background: var(--color-surface);
    border: var(--embed-border, 1px solid #777);
    border-radius: 4px;
    overflow: hidden;
  }

  /* responsive iframe using aspect-ratio when explicit height isn't provided */
  .embed {
    width: 100%;
    height: auto;
    display: block;
    aspect-ratio: var(--embed-aspect, 16/9);
    border: 0;
    background: #f6f6f6;
  }

  .pdf-noscript {
    margin-top: var(--spacing-xs);
  }

  .empty-placeholder {
    padding: var(--spacing-md);
    color: var(--color-medium-gray);
    background: color-mix(in srgb, var(--color-surface) 90%, #fff 10%);
    border-radius: 4px;
  }

  .caption-container {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    padding-top: var(--spacing-xs);
    margin-top: var(--spacing-xs);
  }

  .caption {
    font-size: var(--font-size-sm);
    line-height: 1.4;
    color: var(--color-text);
  }

  .credit {
    font-size: var(--font-size-xs);
    color: var(--color-medium-gray);
    font-style: italic;
  }
</style>
