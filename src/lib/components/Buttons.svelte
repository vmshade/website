<script lang="ts">
    type Button = { src: string; alt: string };

    const buttons: Button[] = [
        { src: '/buttons/miku.gif', alt: 'Miku' },
        { src: '/buttons/konata.gif', alt: 'Luckystar' },
        { src: '/buttons/neocities_button.gif', alt: 'Neocities' },
        { src: '/buttons/pokemon.gif', alt: 'Pokemon' },
        { src: '/buttons/vmshade.gif', alt: 'vmshade' }
    ];
</script>

<div class="buttons">
    {#each buttons as b}
        <img src={b.src} alt={b.alt} width="88" height="31" loading="lazy" />
    {/each}
</div>

<style>
    .buttons {
        display: flex;
        flex-wrap: wrap;
        gap: 6px;
        margin: 5px 0;
    }
    img {
        display: block;
        width: 88px;
        height: 31px;
        image-rendering: pixelated;
    }
</style>