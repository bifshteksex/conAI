<!-- src/routes/+layout.svelte -->
<!-- This is the root layout for the entire app -->
<script lang="ts">
	import { page } from '$app/stores';
	// Placeholder for auth logic; in real app, use stores or hooks for authentication
	const isAuthenticated = false; // Replace with actual auth check

	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<div class="flex min-h-screen flex-col bg-gray-50 font-sans">
	<header class="bg-white shadow-md">
		<nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
			<a href="/" class="text-2xl font-bold text-indigo-600">ContentAI Optimizer</a>
			<div class="space-x-4">
				{#if $page.url.pathname !== '/'}
					<a href="/dashboard" class="text-gray-600 hover:text-indigo-600">Dashboard</a>
					<a href="/editor" class="text-gray-600 hover:text-indigo-600">Editor</a>
				{/if}
				{#if isAuthenticated}
					<button class="rounded-md bg-indigo-600 px-4 py-2 text-white hover:bg-indigo-700"
						>Logout</button
					>
				{:else}
					<a href="/login" class="text-indigo-600 hover:text-indigo-700">Login</a>
					<a
						href="/signup"
						class="rounded-md bg-indigo-600 px-4 py-2 text-white hover:bg-indigo-700">Sign Up</a
					>
				{/if}
			</div>
		</nav>
	</header>

	<main class="flex-grow">
		<slot />
	</main>

	<footer class="bg-gray-800 py-4 text-white">
		<div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
			&copy; 2025 ContentAI Optimizer. All rights reserved.
		</div>
	</footer>
</div>
