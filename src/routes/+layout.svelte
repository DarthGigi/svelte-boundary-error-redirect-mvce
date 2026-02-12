<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import { searchUser } from '$lib/shared/api.remote';
	import { users } from '$lib/users';
	import './layout.css';

	let { children } = $props();
	let searchQuery = $state('');
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="mx-auto mb-4 block w-full max-w-md space-y-2">
	<input
		type="search"
		placeholder="Search for a user..."
		class="block w-full rounded border-2 border-neutral-300 px-4 py-2"
		bind:value={searchQuery}
		onchange={async () => await searchUser(searchQuery)}
	/>
	Valid search queries: {users.map((u) => u.username).join(', ')}
</div>
{@render children()}
