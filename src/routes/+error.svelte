
<script>
    import { page } from '$app/state';
</script>

<svelte:head>
    <title>404</title>
</svelte:head>

<div class="error">
    <img src="/lilith-error.gif" alt="vmshade" class="logo" />
    <h2>404 - This page could not be found.</h2>
</div>

<style>
    .logo {
    width: 498px;
    height: 380px;
    object-fit: contain;
    margin-bottom: 1rem;
    border-radius: 15px;
    }

    .error {
        min-height: 80vh;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        text-align: center;
    }

    h2 {
        margin: 0;
        color: var(--text-color);
    }
</style>
