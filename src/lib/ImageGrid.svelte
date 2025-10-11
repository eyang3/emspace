<script lang="ts">
    export let images: string[] = [];
</script>

<!-- Grid panel matching the attached wireframe: bordered container with inner grid -->
<div class="grid-panel" role="list">
    <div class="grid-inner">
        {#each images as src, i}
            <div class="grid-item" role="listitem">
                <div
                    class="grid-content"
                    role="button"
                    tabindex="0"
                    aria-label={`Open image ${i + 1}`}
                >
                    {#if src}
                        <img
                            {src}
                            alt={`Placeholder ${i + 1}`}
                            loading="lazy"
                        />
                    {:else}
                        <div class="placeholder" aria-hidden="true"></div>
                    {/if}
                </div>
            </div>
        {/each}
    </div>
</div>

<style>
    /* Panel around the grid to match the wireframe */
    .grid-panel {
        background: transparent;
        padding: 0; /* remove outer padding/border to match request */
        box-sizing: border-box;
    }

    .grid-inner {
        display: grid;
        grid-template-columns: repeat(
            3,
            1fr
        ); /* 3 columns as in the wireframe */
        gap: 20px;
        align-items: stretch;
    }

    .grid-item {
        background: #fff; /* restore per-image background */
        border: 1px solid var(--border-color); /* restore per-image border */
        display: flex;
        align-items: center;
        justify-content: center;
        position: relative;
        overflow: hidden;
        height: 150px; /* taller boxes to match the wireframe proportions */
    }

    .grid-content {
        width: 100%;
        height: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        position: relative;
    }

    .grid-item img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        display: block;
    }
    /* Placeholder X is shown only for empty items */
    .placeholder {
        width: 100%;
        height: 100%;
        display: block;
        position: relative;
        background: transparent;
    }

    .placeholder::before,
    .placeholder::after {
        content: "";
        position: absolute;
        left: 50%;
        top: 50%;
        transform-origin: center;
        width: 70%;
        height: 2px;
        background-color: var(--border-color);
    }

    .placeholder::before {
        transform: translate(-50%, -50%) rotate(45deg);
    }

    .placeholder::after {
        transform: translate(-50%, -50%) rotate(-45deg);
    }

    /* Hover / focus states for grid items */
    .grid-item:hover,
    .grid-item:focus {
        box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
        transform: translateY(-3px);
        transition:
            transform 0.12s ease,
            box-shadow 0.12s ease;
        outline: none;
    }

    .grid-content:focus {
        box-shadow: 0 0 0 3px rgba(0, 120, 212, 0.12);
        outline: none;
    }

    /* Responsive: keep 3 columns at large widths, 2 columns on medium, 1 on small */
    @media (max-width: 1000px) {
        .grid-inner {
            grid-template-columns: repeat(2, 1fr);
        }
    }

    @media (max-width: 480px) {
        .grid-inner {
            grid-template-columns: 1fr;
        }
        .grid-item {
            height: 180px;
        }
    }
</style>
