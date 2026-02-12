<script lang="ts">
	import { page } from '$app/state';
	import User from '$lib/components/User.svelte';
	import { getUser } from '$lib/shared/api.remote';
</script>

<svelte:boundary>
	{#snippet pending()}
		<div class="flex h-screen items-center justify-center">
			<div class="text-center">
				<h1 class="mb-4 text-4xl font-bold">Searching for User...</h1>
				<p class="mb-6 text-lg">Looking for a user with the name '{page.params.query}'...</p>
			</div>
		</div>
	{/snippet}

	<User data={await getUser(page.params.query || '')} />

	{#snippet failed(err, reset)}
		<div class="flex h-screen items-center justify-center">
			<div class="text-center">
				<h1 class="mb-4 text-4xl font-bold">User Not Found</h1>
				<p class="mb-6 text-lg">No user with the name '{page.params.query}' was found.</p>
				<p>{err}</p>
				<button onclick={reset} class="rounded bg-red-500 px-4 py-2 text-white hover:bg-red-600">
					Try Again
				</button>
			</div>
		</div>
	{/snippet}
</svelte:boundary>
