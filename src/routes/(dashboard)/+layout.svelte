<script lang="ts">
	import Navbar from '../../lib/components/Navbar.svelte';
	import { goto } from '$app/navigation';
	import { setCartState } from '$lib/Cart.svelte';
	// import { getUserState } from '$lib/state.svelte';
	// import cart from '$lib/Cart.svelte';
	const { children, data } = $props();

	const user = $derived(data.user);
	const isSubscribed = $derived(data.isSubscribed || false);
	const cart = setCartState(data.cartItems);
	// const UserState = getUserState();
	// const { user, name } = UserState;
	// $inspect(data.user, ' ::dashboard layout state');

	const handleLogout = async () => {
		const response = await fetch('/api/logout', {
			method: 'POST',
			headers: { 'Content-Type': 'application/json' }
		});

		if (!response.ok) {
			console.error('Failed to log out');
		}

		// UserState.user = null;
		console.log(await response.json());
		await goto('/', { invalidateAll: true });
	};
</script>

<div class="m-5">
	<a href="/"><img src="/kLawLogo.png" alt="logo" class="h-10 md:h-12 lg:h-20" /> </a>
</div>

<Navbar {user} {isSubscribed} {cart} {handleLogout} />
<div class="min-h-screen bg-gray-50">
	{@render children?.()}
</div>
