<script lang="ts">
	import { fade, slide } from 'svelte/transition';
	import CartItem from '../../lib/components/CartItem.svelte';

	interface Props {
		user: any;
		isSubscribed: boolean;
		cart: any;
		handleLogout: () => void;
	}

	let { user, isSubscribed, cart, handleLogout }: Props = $props();

	let menuOpen = $state(false);
</script>

<header class="bg-fadeblack relative flex items-center justify-between p-2 text-white">
	<!-- Hamburger Menu for Mobile -->
	<button
		class="rounded-md p-2 transition-colors hover:bg-white/10 md:hidden"
		onclick={() => (menuOpen = !menuOpen)}
		aria-label="Toggle menu"
	>
		<i class="bi bi-list text-xl"></i>
	</button>

	<!-- Desktop Navigation -->
	<nav class="hidden items-center md:flex">
		<ul class="flex">
			<li class="hover:text-secondary mx-4 transition-colors">
				<a href="/product">Products</a>
			</li>
			{#if user && isSubscribed}
				<li class="hover:text-secondary mx-4 transition-colors">
					<!-- Reason: Provide quick access to legislation status table for subscribed users only -->
					<a href="/legislation">Legislation Status</a>
				</li>
			{/if}
			<li class="hover:text-secondary mx-4 transition-colors">
				<a href="/subscription">Subscription</a>
			</li>

			{#if user}
				<li class="hover:text-secondary mx-4 transition-colors">
					<a href="/purchases">Purchases</a>
				</li>
			{/if}
		</ul>
	</nav>

	<div class="flex items-center">
		{#if user}
			<a class="hover:text-secondary mx-4 hidden transition-colors md:block" href="/profile">My Account</a>
		{/if}
		<button
			class="hover:border-secondary rounded-md p-1 transition-colors hover:border-b"
			onclick={() => (cart.cartopen = !cart.cartopen)}
		>
			My Cart: {cart.cartStats.quantity}</button
		>
		{#if user}
			<button
				class="hover:text-secondary mx-4 transition-colors"
				onclick={() => {
					handleLogout();
				}}>Logout</button
			>
		{:else}
			<div class="mx-4 hidden transition-colors md:block">
				<a href="/login" class="hover:text-secondary">Login</a> or
				<a href="/register" class="hover:text-secondary">Register</a>
			</div>
		{/if}
	</div>
</header>

<!-- Mobile Menu Overlay -->
{#if menuOpen}
	<div
		class="fixed inset-0 z-40 bg-black/30 backdrop-blur-[1px] md:hidden"
		onclick={() => (menuOpen = false)}
		aria-hidden="true"
	></div>
{/if}

<!-- Mobile Menu -->
{#if menuOpen}
	<div
		class="bg-fadeblack absolute top-30 right-0 left-0 z-50 mx-1 text-white shadow-lg md:hidden"
		transition:slide={{ duration: 300 }}
	>
		<ul class="flex flex-col divide-y divide-white/20 p-4">
			<li class="py-2">
				<a
					href="/product"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Products
				</a>
			</li>
			{#if user && isSubscribed}
				<li class="py-2">
					<a
						href="/legislation"
						class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
						onclick={() => (menuOpen = false)}
					>
						Legislation Status
					</a>
				</li>
			{/if}
			<li class="py-2">
				<a
					href="/subscription"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Subscription
				</a>
			</li>
			{#if user}
				<li class="py-2">
					<a
						href="/purchases"
						class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
						onclick={() => (menuOpen = false)}
					>
						Purchases
					</a>
				</li>
				<li class="py-2">
					<a
						href="/profile"
						class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
						onclick={() => (menuOpen = false)}
					>
						My Account
					</a>
				</li>
			{/if}
			{#if user}
				<li class="py-2">
					<button
						class="w-full rounded-md px-3 py-2 text-left transition-colors hover:bg-white/10"
						onclick={() => {
							handleLogout();
							menuOpen = false;
						}}
					>
						Logout
					</button>
				</li>
			{:else}
				<li class="py-2">
					<a
						href="/login"
						class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
						onclick={() => (menuOpen = false)}
					>
						Login
					</a>
				</li>
				<li class="py-2">
					<a
						href="/register"
						class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
						onclick={() => (menuOpen = false)}
					>
						Register
					</a>
				</li>
			{/if}
		</ul>
	</div>
{/if}

<!-- CART -->
{#if cart.cartopen}
	<div
		class="absolute top-28 right-0 rounded-md z-10 bg-white shadow-lg"
		in:fade={{ duration: 200 }}
		out:fade={{ duration: 100 }}
	>
		<div class="fixed inset-0" aria-hidden="true" onclick={() => (cart.cartopen = false)}></div>
		<div class="relative p-4">
			<h2 class="text-lg font-bold">Your cart</h2>
			<button
				class="absolute top-3 right-2 rounded-full p-1 font-semibold hover:bg-gray-100"
				aria-label="close cart"
				onclick={() => (cart.cartopen = false)}>X</button
			>

			<!-- Cart items -->
			{#if cart.cartStats.quantity}
				{#each cart.cartItems as item, i}
					<CartItem {item} />
				{/each}
				<div class="mt-3">
					<p class="font-semibold">Total: {cart.cartStats.total.toFixed(2)}</p>
				</div>

				<a href={user ? '/checkout' : '/login'} onclick={() => (cart.cartopen = false)}>
					<button
						class="hover:bg-primary rounded-md border border-gray-300 px-2 py-1 transition-colors hover:text-white"
					>
						Proceed to checkout
					</button>
				</a>
			{:else}
				<div>
					<i class="text-sm">Your cart is empty</i>
				</div>
			{/if}
		</div>
	</div>
{/if}
