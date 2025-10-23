<script lang="ts">
	import AdminNavbar from '../../lib/components/AdminNavbar.svelte';
	import { goto } from '$app/navigation';

	const { children } = $props();

	const handleLogout = async () => {
		const response = await fetch('/api/logout', {
			method: 'POST',
			headers: { 'Content-Type': 'application/json' }
		});

		if (!response.ok) console.error('Failed to log out');

		console.log(await response.json());
		goto('/', { invalidateAll: true });
	};
</script>

<AdminNavbar {handleLogout} />

{@render children?.()}
