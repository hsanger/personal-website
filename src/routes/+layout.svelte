<script lang="ts">
	import "./layout.css";
	import favicon from "#lib/assets/favicon.svg";
	import type { LayoutProps } from "./$types";

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>Henry Sanger</title>
</svelte:head>

{@render children()}

<style>
	@reference "tailwindcss";

	:global(html, body) {
		height: 100%;
	}

	:global(body) {
		background-color: theme(--color-gray-900);
		color: theme(--color-gray-50);
		font-family: "JetBrains Mono", monospace;
	}
</style>
