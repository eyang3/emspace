<script lang="ts">
    import ImageGrid from "$lib/ImageGrid.svelte";
    import ProfileMenu from "$lib/ProfileMenu.svelte";

    let images: string[] = Array(12).fill(
        "https://via.placeholder.com/150x100",
    ); // Placeholder images with adjusted dimensions

    let menuOpen = false;
    const menuItems = ["Profile", "Account", "History", "DMs", "Logout"];

    function toggleMenu() {
        menuOpen = !menuOpen;
    }

    function closeMenu() {
        console.log("triggered");
        menuOpen = false;
    }

    function onMenuSelect(e: CustomEvent) {
        const item = e.detail.item as string;
        menuOpen = false;
        // TODO: wire menu actions
        console.log("menu select", item);
    }
</script>

<div class="page-layout">
    <aside class="side-column">
        <div class="large-image-placeholder">
            <!-- Optional: Add an image here if needed, e.g., <img src="https://via.placeholder.com/200x150" alt="Large Placeholder"> -->
        </div>

        <div class="side-spacer"></div>

        <div class="side-bottom">
            <button class="create-button">Create</button>
        </div>
    </aside>

    <main class="main-column">
        <div class="header-section">
            <div class="search-section">
                <div class="search-bar">
                    <svg
                        class="search-icon"
                        viewBox="0 0 24 24"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                    >
                        <circle cx="11" cy="11" r="8"></circle>
                        <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
                    </svg>
                    <input
                        type="text"
                        placeholder="Search"
                        aria-label="Search images"
                    />
                </div>
                <div style="position:relative;">
                    <div
                        class="profile-icon profile-trigger"
                        role="button"
                        tabindex="0"
                        aria-haspopup="true"
                        aria-label="Account"
                        on:click={toggleMenu}
                        on:keydown={(e) => e.key === "Enter" && toggleMenu()}
                        on:blur={closeMenu}
                    >
                        <svg
                            viewBox="0 0 24 24"
                            fill="none"
                            stroke="currentColor"
                            stroke-width="2"
                            stroke-linecap="round"
                            stroke-linejoin="round"
                        >
                            <path
                                d="M5.52 19c.64-2.2 1.84-3.58 3.32-4.33C10.15 13.9 12 13 12 13s1.85.9 3.16 1.67c1.48.75 2.68 2.13 3.32 4.33M12 6a3 3 0 100 6 3 3 0 000-6z"
                            ></path>
                        </svg>
                    </div>
                    <ProfileMenu
                        open={menuOpen}
                        items={menuItems}
                        on:close={closeMenu}
                        on:select={onMenuSelect}
                    />
                </div>
            </div>
        </div>

        <ImageGrid {images} />
    </main>
</div>

<style>
    :root {
        --window-bg: #f0f0f0;
        --border-color: #d0d0d0;
        --title-bar-bg: #e0e0e0;
        --button-bg: #e6e6e6;
        --button-border: #cccccc;
        --search-border: #cccccc;
        --text-color: #333;
    }
    :global(body) {
        margin: 0;
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
            Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        background-color: #fafafa;
    }

    /* Page layout: side column (1/8) + main column (7/8) */
    .page-layout {
        display: flex;
        width: 100%;
        max-width: 1200px;
        gap: 20px;
        padding: 20px;
        box-sizing: border-box;
    }

    .side-column {
        width: 12.5%; /* 1/8 */
        min-width: 80px;
        max-width: 220px;
        display: flex;
        flex-direction: column;
        height: calc(100vh - 80px);
    }

    .main-column {
        width: calc(100% - 12.5% - 20px); /* remaining space minus gap */
        flex: 1 1 auto;
        display: flex;
        flex-direction: column;
    }

    /* Spacer keeps the create button stuck to the bottom of the side column */
    .side-spacer {
        flex: 1 1 auto;
    }

    .header-section {
        display: block;
        margin-bottom: 12px;
    }

    .large-image-placeholder {
        width: 100%;
        aspect-ratio: 4 / 3;
        border: 1px solid var(--border-color);
        background-color: #fff;
        display: flex;
        justify-content: center;
        align-items: center;
        position: relative;
        overflow: hidden; /* Ensure X stays within bounds if it were a real image */
    }

    .large-image-placeholder::before,
    .large-image-placeholder::after {
        content: "";
        position: absolute;
        width: 70%;
        height: 2px;
        background-color: var(--border-color);
    }

    .large-image-placeholder::before {
        transform: rotate(45deg);
    }

    .large-image-placeholder::after {
        transform: rotate(-45deg);
    }

    .search-section {
        display: flex;
        align-items: center;
        gap: 15px;
        justify-content: flex-end; /* right-justify on desktop */
    }

    .search-bar {
        display: flex;
        align-items: center;
        border: 1px solid var(--search-border);
        border-radius: 5px;
        padding: 5px 10px;
        background-color: #fff;
        width: 300px; /* Adjust as needed */
    }

    .search-icon {
        width: 18px;
        height: 18px;
        color: #888;
        margin-right: 8px;
    }

    .search-bar input {
        border: none;
        outline: none;
        flex-grow: 1;
        font-size: 14px;
        color: var(--text-color);
        background-color: transparent;
    }

    .profile-icon {
        width: 30px;
        height: 30px;
        border: 1px solid var(--search-border);
        border-radius: 50%;
        background-color: #fff;
        display: flex;
        justify-content: center;
        align-items: center;
        color: #888;
    }

    .profile-icon svg {
        width: 20px;
        height: 20px;
    }

    /* image grid styles moved to src/lib/ImageGrid.svelte */

    .create-button {
        padding: 10px 12px;
        background-color: var(--button-bg);
        border: 1px solid var(--button-border);
        border-radius: 5px;
        cursor: pointer;
        font-size: 14px;
        color: var(--text-color);
        outline: none;
        transition: background-color 0.2s;
        width: 100%;
    }

    .create-button:hover {
        background-color: #dcdcdc;
    }

    /* focus styles */
    .search-bar input:focus {
        outline: none;
        box-shadow: 0 0 0 3px rgba(0, 120, 212, 0.12);
        border-radius: 4px;
    }

    .profile-icon:focus {
        outline: none;
        box-shadow: 0 0 0 3px rgba(0, 120, 212, 0.12);
        border-radius: 50%;
    }

    /* Mobile layout: stack columns vertically */
    @media (max-width: 760px) {
        .page-layout {
            flex-direction: column;
            gap: 12px;
            padding: 12px;
        }

        .side-column {
            width: 100%;
            max-width: none;
            height: auto;
            flex-direction: row;
            align-items: flex-start;
            gap: 12px;
        }

        .large-image-placeholder {
            width: 120px;
            aspect-ratio: 4/3;
            flex: 0 0 auto;
        }

        .side-spacer {
            display: none;
        }

        .side-bottom {
            width: 100%;
            display: flex;
            justify-content: flex-end;
            position: sticky;
            bottom: 12px; /* keep it visible above the viewport edge */
            z-index: 20;
            background: transparent;
        }

        .main-column {
            width: 100%;
        }

        .search-section {
            width: 100%;
            justify-content: space-between; /* revert to spaced layout on mobile */
        }

        .search-bar {
            width: 100%;
        }
    }
</style>
