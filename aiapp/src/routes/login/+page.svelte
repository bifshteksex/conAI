<!-- src/routes/login/+page.svelte -->
<!-- Basic Login Page (add similar for /signup) -->
<script lang="ts">
	let email = '';
	let password = '';
	let error = '';

	async function handleLogin(event: Event) {
		event.preventDefault();
		// Placeholder for auth API
		try {
			// await fetch('/api/login', { method: 'POST', body: JSON.stringify({ email, password }) });
			// Redirect to dashboard
		} catch (err) {
			error = 'Invalid credentials';
		}
	}
</script>

<div class="mx-auto mt-16 max-w-md rounded-lg bg-white p-8 shadow-md">
	<h1 class="mb-6 text-center text-3xl font-bold">Login</h1>
	<form on:submit={handleLogin}>
		<div class="mb-4">
			<label for="email" class="mb-2 block text-gray-700">Email</label>
			<input
				type="email"
				id="email"
				bind:value={email}
				class="w-full rounded-md border border-gray-300 px-4 py-3 focus:outline-none focus:ring-2 focus:ring-indigo-500"
				required
			/>
		</div>
		<div class="mb-6">
			<label for="password" class="mb-2 block text-gray-700">Password</label>
			<input
				type="password"
				id="password"
				bind:value={password}
				class="w-full rounded-md border border-gray-300 px-4 py-3 focus:outline-none focus:ring-2 focus:ring-indigo-500"
				required
			/>
		</div>
		{#if error}
			<p class="mb-4 text-red-600">{error}</p>
		{/if}
		<button
			type="submit"
			class="w-full rounded-md bg-indigo-600 px-4 py-3 text-white hover:bg-indigo-700">Login</button
		>
	</form>
	<p class="mt-4 text-center text-gray-600">
		Don't have an account? <a href="/signup" class="text-indigo-600 hover:text-indigo-700"
			>Sign Up</a
		>
	</p>
</div>
