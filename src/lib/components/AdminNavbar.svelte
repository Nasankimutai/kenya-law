<script lang="ts">
	import { slide } from 'svelte/transition';

	interface Props {
		handleLogout: () => void;
	}

	let { handleLogout }: Props = $props();

	let menuOpen = $state(false);
</script>

<div class="m-5">
	<a href="/admin/product">
		<img src="/kLawLogo.png" alt="logo" class="h-10 md:h-12 lg:h-20" />
	</a>
</div>

<header class="bg-fadeblack relative flex justify-between overflow-auto p-2 text-white">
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
		<ul class="flex space-x-5">
			<li class=" hover:text-secondary ml-4 transition-colors">
				<a href="/admin/product">Products</a>
			</li>
			<li class="hover:text-secondary transition-colors"><a href="/admin/order">Orders</a></li>
			<li class="hover:text-secondary transition-colors"><a href="/admin/promotions">Promotions</a></li>
			<li class="hover:text-secondary transition-colors"><a href="/admin/reports">Reports</a></li>
			<li class="hover:text-secondary transition-colors"><a href="/admin/legislation">Legislation</a></li>
			<!-- <li class="transition-colors hover:text-secondary"><a href="/admin/users">Users</a></li> -->
			<li class="hover:text-secondary transition-colors"><a href="/admin/category">Categories</a></li>
			<li class="hover:text-secondary transition-colors"><a href="/admin/subscription">Subscription Plans</a></li>

			<!-- <li class="hover:text-secondary transition-colors"><a href="/admin/convenienceFee">Convenience Fee</a></li> -->
		</ul>
	</nav>
	<div class="flex items-center space-x-5">
		<a class="hover:text-secondary hidden transition-colors md:block" href="/admin/profile">Account</a>

		<button
			class="hover:border-primary rounded-sm border border-transparent p-1 transition-colors"
			onclick={() => {
				handleLogout();
			}}>Logout</button
		>
	</div>
</header>

<!-- Mobile Menu Overlay -->
{#if menuOpen}
	<div
		class="fixed inset-0 z-40 bg-black/50 backdrop-blur-[2px] md:hidden"
		onclick={() => (menuOpen = false)}
		aria-hidden="true"
	></div>
{/if}

<!-- Mobile Menu -->
{#if menuOpen}
	<div
		class="bg-fadeblack absolute top-30 right-0 left-0 z-50 text-white shadow-lg md:hidden"
		transition:slide={{ duration: 300 }}
	>
		<ul class="flex flex-col divide-y divide-white/20 p-4">
			<li class="py-3">
				<a
					href="/admin/product"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Products
				</a>
			</li>
			<li class="py-3">
				<a
					href="/admin/order"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Orders
				</a>
			</li>
			<li class="py-3">
				<a
					href="/admin/promotions"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Promotions
				</a>
			</li>
			<li class="py-3">
				<a
					href="/admin/reports"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Reports
				</a>
			</li>
			<li class="py-3">
				<a
					href="/admin/legislation"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Legislation
				</a>
			</li>
			<li class="py-3">
				<a
					href="/admin/category"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Categories
				</a>
			</li>
			<li class="py-3">
				<a
					href="/admin/subscription"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Subscription Plans
				</a>
			</li>
			<li class="py-3">
				<a
					href="/admin/profile"
					class="block rounded-md px-3 py-2 transition-colors hover:bg-white/10"
					onclick={() => (menuOpen = false)}
				>
					Account
				</a>
			</li>
			<li class="py-3">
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
		</ul>
	</div>
{/if}
