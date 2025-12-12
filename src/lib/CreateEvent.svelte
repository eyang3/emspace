<script>
    import { createEventDispatcher } from "svelte";

    const dispatch = createEventDispatcher();
    let showPopup = $state(false);
    let image = null;
    let description = "";
    let peopleLimit = "";
    let coverCharge = 0;
    let venmoLink = "";

    function handleSubmit() {
        const eventData = {
            image,
            description,
            peopleLimit,
            coverCharge,
            venmoLink,
        };
        dispatch("createEvent", eventData);
        resetForm();
        showPopup = false;
    }

    function resetForm() {
        image = null;
        description = "";
        peopleLimit = "";
        coverCharge = 0;
        venmoLink = "";
    }

    $effect: {
        if (coverCharge && !isNaN(coverCharge)) {
            coverCharge = parseFloat(coverCharge).toFixed(2);
            coverCharge = `$${coverCharge}`;
        }
    }
</script>

<button class="create-button" onclick={() => (showPopup = true)}>Create</button>
{#if showPopup}
    <div class="overlay" onclick={() => (showPopup = false)}></div>
    <div class="popup">
        <form onsubmit={handleSubmit}>
            <div class="form-group">
                <label for="image">Upload Image</label>
                <input type="file" id="image" bind:this={image} />
            </div>

            <div class="form-group">
                <label for="description">Event Description</label>
                <textarea id="description" bind:value={description}></textarea>
            </div>

            <div class="form-group">
                <label for="peopleLimit">People Limit</label>
                <input
                    type="number"
                    id="peopleLimit"
                    bind:value={peopleLimit}
                />
            </div>

            <div class="form-group">
                <label for="coverCharge">Cover Charge (Optional)</label>
                <input type="text" id="coverCharge" bind:value={coverCharge} />
            </div>

            <div class="form-group">
                <label for="venmoLink">Venmo Link (Optional)</label>
                <input type="url" id="venmoLink" bind:value={venmoLink} />
            </div>

            <div class="form-actions">
                <button
                    class="create-button"
                    type="button"
                    onclick={() => (showPopup = false)}>Cancel</button
                >
                <button class="create-button" type="submit">Create</button>
            </div>
        </form>
    </div>
{/if}

<style>
    .popup {
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        background: white;
        padding: 2rem;
        box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        border-radius: 8px;
        z-index: 1000;
    }

    .overlay {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0, 0, 0, 0.5);
        z-index: 999;
    }

    .form-group {
        margin-bottom: 1rem;
    }

    .form-group label {
        display: block;
        margin-bottom: 0.5rem;
    }

    .form-group input,
    .form-group textarea {
        width: 100%;
        padding: 0.5rem;
        border: 1px solid #ccc;
        border-radius: 4px;
    }

    .form-actions {
        display: flex;
        justify-content: flex-end;
        gap: 1rem;
    }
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
</style>
