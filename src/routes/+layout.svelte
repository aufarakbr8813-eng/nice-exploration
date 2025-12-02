<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<meta name="description" content="Petualangan seru seekor ikan di laut dalam" />
</svelte:head>

{@render children()}
