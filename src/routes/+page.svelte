<script lang="ts">
	import { resolve } from '$app/paths';
</script>

<div class="space-y-4">
	<div>
		Steps to reproduce:
		<ol class="list-inside list-decimal">
			<li>
				Go to an invalid search url, e.g. <a
					href={resolve('/search/[query]', { query: 'invaliduser' })}
					class="text-blue-500 underline"
				>
					/search/invaliduser
				</a>
			</li>
			<li>Search for an existing user in the top search box</li>
			<li>
				A client side redirect is triggered but the error doesn't get cleared, nor does the new user
				get loaded (the getUser RF query isn't run). Refreshing the page will load the new user
				correctly.
			</li>
		</ol>
	</div>

	<div>
		Expected behavior:
		<ul class="list-inside list-disc">
			<li>The error should be cleared when a new search is made</li>
			<li>The new user should be loaded and displayed without needing to refresh the page</li>
		</ul>
	</div>

	If you search for a user that exists, and then another one that exists, it works as expected.
</div>
