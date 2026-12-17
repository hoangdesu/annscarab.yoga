<!--
  Editorial gallery: one featured photo beside two supporting photos that share its height.
  Mobile first: stacked feature, then two-up; desktop: feature left, tiles stacked right.
-->
<script lang="ts">
  import type { GalleryPhoto } from '$lib/content/images';
  import GalleryTile from './GalleryTile.svelte';

  let { photos }: { photos: GalleryPhoto[] } = $props();

  const [featured, ...rest] = $derived(photos);
</script>

<div class="gallery">
  {#if featured}
    <GalleryTile photo={featured} class="feature" sizes="(min-width: 1024px) 44rem, 100vw" />
  {/if}
  {#each rest as photo, i (photo.caption)}
    <GalleryTile
      {photo}
      class="tile-{i + 1}"
      delay={(i % 2) * 150}
      sizes="(min-width: 1024px) 22rem, (min-width: 640px) 50vw, 50vw"
    />
  {/each}
</div>

<style>
  /* Mobile first: feature across the top, supporting photos two to a row beneath. */
  .gallery {
    display: grid;
    gap: 1.5rem 0.875rem;
    grid-template-columns: repeat(2, 1fr);
  }

  .gallery :global(.feature) {
    grid-column: 1 / -1;
  }

  .gallery :global(.feature .frame) {
    aspect-ratio: 4 / 3;
  }

  .gallery :global(.tile:not(.feature) .frame) {
    aspect-ratio: 4 / 5;
  }

  /* Keep captions tidy in narrow two-up columns. */
  .gallery :global(.tile:not(.feature) figcaption) {
    flex-wrap: wrap;
    column-gap: 0.75rem;
    row-gap: 0;
  }

  @media (min-width: 640px) {
    .gallery {
      gap: 2.25rem 1.25rem;
    }

    .gallery :global(.feature .frame) {
      aspect-ratio: 16 / 10;
    }

    .gallery :global(.tile:not(.feature) .frame) {
      aspect-ratio: 1 / 1;
    }
  }

  @media (min-width: 1024px) {
    .gallery {
      grid-template-columns: repeat(12, 1fr);
      gap: 2rem 1.75rem;
      align-items: stretch;
    }

    .gallery :global(.tile) {
      grid-column: span 4;
    }

    .gallery :global(.tile:not(.feature) .frame) {
      aspect-ratio: 3 / 2;
    }

    /* The feature spans both rows; its photo fills whatever height the two tiles set. */
    .gallery :global(.feature) {
      grid-column: 1 / span 8;
      grid-row: 1 / span 2;
    }

    .gallery :global(.feature .frame) {
      aspect-ratio: auto;
    }

    .gallery :global(.feature .frame picture),
    .gallery :global(.feature .frame img) {
      position: absolute;
      inset: 0;
    }

    .gallery :global(.tile-1),
    .gallery :global(.tile-2) {
      grid-column: 9 / span 4;
    }

    /* Any further photos continue in an even row beneath. */
    .gallery :global(.tile-3),
    .gallery :global(.tile-3 ~ .tile) {
      grid-column: span 4;
    }
  }
</style>
