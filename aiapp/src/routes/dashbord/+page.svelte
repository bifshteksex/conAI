<!-- src/routes/dashboard/+page.svelte -->
<!-- Dashboard: List of projects, metrics, etc. Assume protected route -->
<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';

	// Placeholder data; fetch from backend in real app
	let projects = [
		{ id: 1, name: 'Blog Post Optimization', status: 'Draft', seoScore: 85 },
		{ id: 2, name: 'Email Campaign', status: 'Published', seoScore: 92 }
	];

	onMount(async () => {
		// Check auth; redirect if not logged in
		const isAuthenticated = true; // Replace with real check
		if (!isAuthenticated) goto('/');

		// Fetch projects from backend
		// projects = await (await fetch('/api/projects')).json();
	});

	function openEditor(id: number) {
		goto(`/editor/${id}`);
	}
</script>

<div class="mx-auto max-w-7xl px-4 py-8 sm:px-6 lg:px-8">
	<h1 class="mb-6 text-3xl font-bold">Dashboard</h1>

	<div class="mb-8">
		<a href="/editor/new" class="rounded-md bg-indigo-600 px-4 py-2 text-white hover:bg-indigo-700"
			>Create New Project</a
		>
	</div>

	<div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
		{#each projects as project}
			<div class="rounded-lg bg-white p-6 shadow-md">
				<h2 class="mb-2 text-xl font-semibold">{project.name}</h2>
				<p class="mb-4 text-gray-600">Status: {project.status} | SEO Score: {project.seoScore}%</p>
				<button
					on:click={() => openEditor(project.id)}
					class="text-indigo-600 hover:text-indigo-700">Edit</button
				>
			</div>
		{/each}
	</div>
</div>
