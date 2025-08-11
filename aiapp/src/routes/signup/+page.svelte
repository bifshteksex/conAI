<!-- src/routes/signup/+page.svelte -->
<!-- Similar to login, but for signup -->
<script lang="ts">
	let email = '';
	let password = '';
	let confirmPassword = '';
	let error = '';

	async function handleSignup(event: Event) {
		event.preventDefault();
		if (password !== confirmPassword) {
			error = 'Passwords do not match';
			return;
		}
		// Placeholder for auth API
		try {
			// await fetch('/api/signup', { method: 'POST', body: JSON.stringify({ email, password }) });
			// Redirect to dashboard
		} catch (err) {
			error = 'Signup failed';
		}
	}
</script>

<div class="mx-auto mt-16 max-w-md rounded-lg bg-white p-8 shadow-md">
	<h1 class="mb-6 text-center text-3xl font-bold">Sign Up</h1>
	<form on:submit={handleSignup}>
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
		<div class="mb-4">
			<label for="password" class="mb-2 block text-gray-700">Password</label>
			<input
				type="password"
				id="password"
				bind:value={password}
				class="w-full rounded-md border border-gray-300 px-4 py-3 focus:outline-none focus:ring-2 focus:ring-indigo-500"
				required
			/>
		</div>
		<div class="mb-6">
			<label for="confirmPassword" class="mb-2 block text-gray-700">Confirm Password</label>
			<input
				type="password"
				id="confirmPassword"
				bind:value={confirmPassword}
				class="w-full rounded-md border border-gray-300 px-4 py-3 focus:outline-none focus:ring-2 focus:ring-indigo-500"
				required
			/>
		</div>
		{#if error}
			<p class="mb-4 text-red-600">{error}</p>
		{/if}
		<button
			type="submit"
			class="w-full rounded-md bg-indigo-600 px-4 py-3 text-white hover:bg-indigo-700"
			>Sign Up</button
		>
	</form>
	<p class="mt-4 text-center text-gray-600">
		Already have an account? <a href="/login" class="text-indigo-600 hover:text-indigo-700">Login</a
		>
	</p>
</div>
