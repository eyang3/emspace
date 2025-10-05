<script lang="ts">
    export let images: string[] = [];
</script>

<div class="image-grid">
    {#each images as src, i}
        <div class="image-box">
            <img {src} alt={`Placeholder ${i + 1}`} loading="lazy" />
        </div>
    {/each}
</div>

<style>
    .image-grid {
        display: grid;
        grid-template-columns: repeat(4, 1fr); /* 4 columns default */
        gap: 15px;
        flex-grow: 1;
        margin-bottom: 20px;
    }

    .image-box {
        width: 100%;
        height: 120px; /* Adjusted to fit the grid better */
        border: 1px solid var(--border-color);
        background-color: #fff;
        display: flex;
        justify-content: center;
        align-items: center;
        position: relative;
        overflow: hidden;
    }

    .image-box img {
        width: 100%;
        height: 100%;
        object-fit: cover;
    }

    /* X for placeholder images */
    .image-box::before,
    .image-box::after {
        content: "";
        position: absolute;
        width: 70%; /* Adjust size of X */
        height: 1px; /* Thickness of X */
        background-color: var(--border-color);
    }

    .image-box::before {
        transform: rotate(45deg);
    }

    .image-box::after {
        transform: rotate(-45deg);
    }

    /* Responsive breakpoints: 4 -> 3 -> 2 -> 1 columns */
    @media (max-width: 1100px) {
        .image-grid {
            grid-template-columns: repeat(3, 1fr);
        }
    }

    @media (max-width: 760px) {
        .image-grid {
            grid-template-columns: repeat(2, 1fr);
        }
        .image-box {
            height: 140px;
        }
    }

    @media (max-width: 420px) {
        .image-grid {
            grid-template-columns: 1fr;
        }
        .image-box {
            height: 160px;
        }
    }
</style>
