<!-- src/routes/+page.svelte -->
<!-- Landing Page: Description, features, and email signup form -->
<script lang="ts">
	import { onMount } from 'svelte';

	let email = '';
	let message = '';

	async function handleSignup(event: Event) {
		event.preventDefault();
		// Placeholder for API call to backend or Mailchimp
		try {
			// await fetch('/api/signup', { method: 'POST', body: JSON.stringify({ email }) });
			message = 'Thank you for signing up!';
		} catch (error) {
			message = 'Error signing up. Try again.';
		}
	}

	onMount(() => {
		// Any init logic
	});
</script>

<div class="mx-auto max-w-7xl px-4 py-16 sm:px-6 lg:px-8">
	<section class="mb-16 text-center">
		<h1 class="mb-4 text-5xl font-bold text-gray-900">AI-Powered Content Optimization</h1>
		<p class="mb-8 text-xl text-gray-600">
			Generate SEO-friendly content, analyze keywords, and boost your marketing with ease.
		</p>
		<a
			href="/signup"
			class="rounded-md bg-indigo-600 px-6 py-3 text-lg text-white hover:bg-indigo-700"
			>Get Started Free</a
		>
	</section>

	<section class="mb-16 grid gap-8 md:grid-cols-3">
		<div class="rounded-lg bg-white p-6 shadow-md">
			<h2 class="mb-4 text-2xl font-semibold">SEO Analysis</h2>
			<p class="text-gray-600">
				Real-time keyword suggestions and score your content's SEO potential.
			</p>
		</div>
		<div class="rounded-lg bg-white p-6 shadow-md">
			<h2 class="mb-4 text-2xl font-semibold">AI Rewriting</h2>
			<p class="text-gray-600">Optimize text for readability, engagement, and search engines.</p>
		</div>
		<div class="rounded-lg bg-white p-6 shadow-md">
			<h2 class="mb-4 text-2xl font-semibold">Integrations</h2>
			<p class="text-gray-600">Seamless with WordPress, Google Analytics, and more.</p>
		</div>
	</section>

	<section class="text-center">
		<h2 class="mb-4 text-3xl font-bold">Join the Waitlist</h2>
		<form on:submit={handleSignup} class="mx-auto max-w-md">
			<div class="flex flex-col gap-4 sm:flex-row">
				<input
					type="email"
					bind:value={email}
					placeholder="Enter your email"
					class="flex-grow rounded-md border border-gray-300 px-4 py-3 focus:outline-none focus:ring-2 focus:ring-indigo-500"
					required
				/>
				<button
					type="submit"
					class="rounded-md bg-indigo-600 px-6 py-3 text-white hover:bg-indigo-700">Sign Up</button
				>
			</div>
			{#if message}
				<p class="mt-4 text-sm {message.includes('Error') ? 'text-red-600' : 'text-green-600'}">
					{message}
				</p>
			{/if}
		</form>
	</section>
</div>
