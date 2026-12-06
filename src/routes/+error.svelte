<script lang="ts">
	import type { ErrorProps } from './$types';
    const {error}: ErrorProps = $props();
</script>

<article style:display="flex" style:flex-direction="column" style:align-items="center" style:justify-content="center" style:height="80lvh" style:width="100%">
    <h1 class="status">
        {error.status}
    </h1>
    <p class="message">
        {#if error.status === 404}
            Ain't nobody here but us chickens!
        {:else}
            {error.message}
        {/if}</p>
</article>

<style>
    .status {
        color: #b4202a;
        font-size: 8rem;
        font-weight: 800;
        margin-block: 1rem;
    }

    .message {
        color: #8f8f8f;
    }
</style>
