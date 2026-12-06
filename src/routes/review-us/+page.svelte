<script lang="ts">
	import { onMount } from 'svelte';

	const GOOGLE_REVIEW_LINK = 'https://g.page/r/CX-2DOpGDJ9YEAE/review';

	onMount(() => {
		window.location.href = GOOGLE_REVIEW_LINK;
	});
</script>

<svelte:head>
	<title>Redirecting to Google Reviews...</title>
	<meta name="robots" content="noindex, follow" />
	<meta http-equiv="refresh" content="0; url={GOOGLE_REVIEW_LINK}" />
</svelte:head>

<main class="flex min-h-screen items-center justify-center bg-black text-white">
	<div class="text-center">
		<h1 class="mb-4 text-2xl">Redirecting to Google Reviews...</h1>
		<p class="mb-4 text-gray-400">If you are not redirected automatically,</p>
		<a href={GOOGLE_REVIEW_LINK} class="text-blue-400 hover:underline">
			click here to leave a review
		</a>
	</div>
</main>
