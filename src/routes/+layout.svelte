<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>rudomotkin.com</title>
	<link rel="icon" href={favicon} />
</svelte:head>

<nav>
	<a href="/" aria-label="rudomotkin.com">
		<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32" width="32" height="32">
		    <path fill="none" stroke-width="2px" d="M18 8C18 15 15 32 7 25-7 12 46-15 23 18 13 32 22 27 26 30" />
		</svg>
	</a>
</nav>

{@render children()}

<style>
    :global(:root) {
        background-color: #0f0f0f;
		font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
		color: #dfdfdf;
    }

	:global(h1) {
		color: #efefef;
	}

	:global(.caption) {
		color: #8f8f8f;
		font-size: 0.85rem;
	}

	nav {
		display: flex;
		justify-content: space-between;
        padding-inline: 5rem;
		padding-block: 0.5rem;

		@media (orientation: portrait) {
			padding-inline: 1rem;
		}
	}

	a {
		position: relative;
		anchor-name: --favicon;
		transition: stroke 0.15s;
		stroke: white;

		&:hover {
			stroke: #ffcf4c;

			&::after {
				background: #ffcf4c;
				width: 28px;
			}
		}
	}

	a::after {
		content: "";
		position-anchor: --favicon;
		position: fixed;
		top: anchor(bottom);
		left: anchor(left);
		justify-self: anchor-center;
		transition: background-color 0.15s, 
		 			width 0.15s;
		width: 0px;
		background: white;
		height: 2px;
	}
</style>
