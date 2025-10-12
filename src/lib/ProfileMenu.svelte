<script lang="ts">
    import { createEventDispatcher, onMount, onDestroy } from "svelte";
    export let open: boolean = false;
    export let items: string[] = [];

    const dispatch = createEventDispatcher();
    let menuRef: HTMLElement | null = null;

    function select(item: string) {
        dispatch("select", { item });
        dispatch("close");
    }

    function handleKey(e: KeyboardEvent) {
        if (e.key === "Escape") dispatch("close");
    }

    function onDocumentClick(e: MouseEvent) {
        const target = e.target as Node | null;
        if (!menuRef) return;
        // close if click is outside the menu and not on the trigger
        if (
            target &&
            !menuRef.contains(target) &&
            !(target as Element).closest(".profile-trigger")
        ) {
            dispatch("close");
        }
    }

    onMount(() => {
        try {
            document.addEventListener("click", onDocumentClick);
            document.addEventListener("keydown", handleKey);
        } catch (e) {}
    });

    onDestroy(() => {
        try {
            document.removeEventListener("click", onDocumentClick);
            document.removeEventListener("keydown", handleKey);
        } catch (e) {}
    });
</script>

{#if open}
    <div
        class="menu"
        bind:this={menuRef}
        role="menu"
        aria-hidden={!open}
        aria-label="Profile menu"
    >
        {#each items as item}
            <div
                class="menu-item"
                role="menuitem"
                tabindex="0"
                on:click={() => select(item)}
                on:keydown={(e) => e.key === "Enter" && select(item)}
            >
                {#if item === "Profile"}
                    <svg
                        class="menu-icon"
                        viewBox="0 0 24 24"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        aria-hidden="true"
                    >
                        <circle cx="12" cy="8" r="3"></circle>
                        <path d="M6 20c0-3.3 3.6-6 6-6s6 2.7 6 6"></path>
                    </svg>
                {:else if item === "Account"}
                    <svg
                        class="menu-icon"
                        viewBox="0 0 24 24"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        aria-hidden="true"
                    >
                        <path d="M12 15.5a3.5 3.5 0 100-7 3.5 3.5 0 000 7z"
                        ></path>
                        <path
                            d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 01-2.83 2.83l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-4 0v-.09a1.65 1.65 0 00-1-1.51 1.65 1.65 0 00-1.82.33l-.06.06A2 2 0 014.27 17.9l.06-.06a1.65 1.65 0 00.33-1.82 1.65 1.65 0 00-1.51-1H3a2 2 0 010-4h.09a1.65 1.65 0 001.51-1 1.65 1.65 0 00-.33-1.82L4.21 6.6A2 2 0 016.9 3.77l.06.06a1.65 1.65 0 001.82.33H9a1.65 1.65 0 001-1.51V3a2 2 0 014 0v.09c.13.69.62 1.24 1.3 1.41.68.17 1.39-.02 1.82-.33l.06-.06A2 2 0 0119.73 6.1l-.06.06a1.65 1.65 0 00-.33 1.82V9c.45.12.88.33 1.25.63.37.3.7.67.95 1.08.25.41.37.87.37 1.34s-.12.93-.37 1.34c-.25.41-.58.78-.95 1.08-.37.3-.8.51-1.25.63v.1z"
                        ></path>
                    </svg>
                {:else if item === "History"}
                    <svg
                        class="menu-icon"
                        viewBox="0 0 24 24"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        aria-hidden="true"
                    >
                        <circle cx="12" cy="12" r="8"></circle>
                        <path d="M12 6v6l4 2"></path>
                    </svg>
                {:else if item === "DMs"}
                    <svg
                        class="menu-icon"
                        viewBox="0 0 24 24"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        aria-hidden="true"
                    >
                        <path
                            d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"
                        ></path>
                    </svg>
                {:else if item === "Logout"}
                    <svg
                        class="menu-icon"
                        viewBox="0 0 24 24"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="2"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        aria-hidden="true"
                    >
                        <path d="M9 21H5a2 2 0 01-2-2V5a2 2 0 012-2h4"></path>
                        <path d="M16 17l5-5-5-5"></path>
                        <path d="M21 12H9"></path>
                    </svg>
                {/if}
                <span class="menu-label">{item}</span>
            </div>
        {/each}
    </div>
{/if}

<style>
    .menu {
        position: absolute;
        right: 0;
        top: calc(100% + 8px);
        background: #fff;
        border: 1px solid var(--border-color);
        border-radius: 8px;
        box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
        min-width: 160px;
        z-index: 40;
        padding: 6px 0;
    }

    .menu-item {
        padding: 10px 14px;
        font-size: 14px;
        color: var(--text-color);
        cursor: pointer;
        white-space: nowrap;
        display: flex;
        align-items: center;
        gap: 10px;
    }

    .menu-item:hover,
    .menu-item:focus {
        background: #f5f5f5;
        outline: none;
    }

    .menu-icon {
        width: 18px;
        height: 18px;
        flex-shrink: 0;
        color: #666;
    }

    .menu-label {
        display: inline-block;
    }
</style>
