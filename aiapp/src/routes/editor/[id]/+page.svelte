<!-- src/routes/editor/[id]/+page.svelte -->
<!-- Editor Page: Text editor with AI optimization tools. Use dynamic route for project ID -->
<!-- For new projects, [id] can be 'new' -->
<script lang="ts">
	import { page } from '$app/stores';
	import { onMount } from 'svelte';

	export let data; // From +page.ts if using load function

	let content = '';
	let seoScore = 0;
	let suggestions = [];
	let loading = false;

	const id = $page.params.id;

	onMount(async () => {
		if (id !== 'new') {
			// Fetch existing project from backend
			// const res = await fetch(`/api/project/${id}`);
			// content = (await res.json()).content;
		}
	});

	async function optimizeContent() {
		loading = true;
		try {
			// Call backend AI endpoint
			// const res = await fetch('/api/optimize', {
			//   method: 'POST',
			//   body: JSON.stringify({ text: content, keywords: 'example keywords' })
			// });
			// const data = await res.json();
			// seoScore = data.score;
			// suggestions = data.suggestions;
			// content = data.optimizedText;
		} catch (error) {
			console.error('Optimization failed');
		}
		loading = false;
	}

	async function saveProject() {
		// POST/PUT to backend
		// await fetch(`/api/project/${id === 'new' ? '' : id}`, {
		//   method: id === 'new' ? 'POST' : 'PUT',
		//   body: JSON.stringify({ content })
		// });
	}
</script>

<div class="mx-auto flex max-w-7xl flex-col gap-8 px-4 py-8 sm:px-6 md:flex-row lg:px-8">
	<div class="flex-grow">
		<h1 class="mb-6 text-3xl font-bold">Content Editor</h1>
		<textarea
			bind:value={content}
			class="h-96 w-full resize-none rounded-md border border-gray-300 p-4 focus:outline-none focus:ring-2 focus:ring-indigo-500"
			placeholder="Paste your content here..."
		></textarea>
		<div class="mt-4 flex space-x-4">
			<button
				on:click={optimizeContent}
				disabled={loading}
				class="rounded-md bg-indigo-600 px-4 py-2 text-white hover:bg-indigo-700 disabled:opacity-50"
			>
				{loading ? 'Optimizing...' : 'Optimize with AI'}
			</button>
			<button
				on:click={saveProject}
				class="rounded-md bg-green-600 px-4 py-2 text-white hover:bg-green-700">Save</button
			>
		</div>
	</div>

	<div class="w-full rounded-lg bg-white p-6 shadow-md md:w-80">
		<h2 class="mb-4 text-2xl font-semibold">SEO Analysis</h2>
		<p class="mb-4 text-gray-600">
			Score: <span class="font-bold {seoScore > 80 ? 'text-green-600' : 'text-yellow-600'}"
				>{seoScore}%</span
			>
		</p>
		<h3 class="mb-2 text-xl font-medium">Suggestions:</h3>
		<ul class="list-disc pl-5 text-gray-600">
			{#each suggestions as suggestion}
				<li>{suggestion}</li>
			{/each}
			{#if suggestions.length === 0}
				<li>No suggestions yet. Optimize to get insights.</li>
			{/if}
		</ul>
	</div>
</div>
