<script lang="ts">
	import { goto } from '$app/navigation';
	import Pagination from '$lib/components/Pagination.svelte';
	const { data } = $props();
	const legislations = $derived(data.legislations || []);
	const activeType = $derived(data.activeType);
	const statusFilter = $derived(data.statusFilter);
	const search = $derived(data.search);
	const page = $derived(data.page);
	const totalPages = $derived(data.totalPages);
	const types = $derived<string[]>(data.types || []);
	const years = $derived<number[]>(data.years || []);
	const activeYear = $derived(data.activeYear ?? null);

	// Derive an enum-like mapping from server-provided types so we don't hardcode literals
	const TYPE = $derived.by(() => Object.fromEntries(types.map((t) => [t, t])) as Record<string, string>);

	// Local mutable filter inputs (initialized from server data once)
	let searchInput = $state(data.search || '');
	let statusInput = $state(data.statusFilter || '');
	// Initialize year filter; keep independent so changing select updates URL only on Apply
	// Initialize year filter once from inbound data (do not depend on reactive activeYear in $state expression)
	let yearInput = $state(data.activeYear == null ? '' : String(data.activeYear)); // empty string means ALL

	function setType(t: string | null) {
		const p = new URLSearchParams(window.location.search);
		if (t) p.set('type', t);
		else p.delete('type');
		p.set('page', '1');
		goto(`/legislation?${p.toString()}`);
	}
	function applyFilters(e?: Event) {
		e?.preventDefault();
		const p = new URLSearchParams(window.location.search);
		if (searchInput) p.set('search', searchInput);
		else p.delete('search');
		if (statusInput) p.set('status', statusInput);
		else p.delete('status');
		if (yearInput)
			p.set('year', yearInput); // specific year
		else p.delete('year'); // ALL years
		p.set('page', '1');
		goto(`/legislation?${p.toString()}`);
	}
	function changePage(delta: number) {
		const newPage = page + delta;
		if (newPage < 1 || newPage > totalPages) return;
		const p = new URLSearchParams(window.location.search);
		p.set('page', String(newPage));
		goto(`/legislation?${p.toString()}`);
	}
	function formatDate(d: string | Date | null) {
		if (!d) return '—';
		const dd = typeof d === 'string' ? new Date(d) : d;
		if (isNaN(dd.getTime())) return '—';

		return dd.toLocaleDateString('en-KE', {
			day: '2-digit',
			month: 'short',
			year: 'numeric'
		});
	}
</script>

<svelte:head>
	<title>Legislation Status</title>
</svelte:head>

<div class="mx-auto max-w-7xl p-6">
	<h1 class="mb-4 text-2xl font-semibold text-gray-800">Legislation Status</h1>

	<!-- Type Tabs -->
	<div class="mb-6 flex flex-wrap gap-2 border-b border-gray-200 pb-2">
		<button
			class="focus:ring-primary/40 rounded px-4 py-2 text-sm font-medium transition-colors focus:ring-2 focus:outline-none {activeType
				? 'text-gray-600 hover:bg-gray-100'
				: 'bg-primary text-white'}"
			onclick={() => setType(null)}>All</button
		>
		{#each types as t}
			<button
				class="focus:ring-primary/40 rounded px-4 py-2 text-sm font-medium transition-colors focus:ring-2 focus:outline-none {activeType ===
				t
					? 'bg-primary text-white'
					: 'text-gray-600 hover:bg-gray-100'}"
				onclick={() => setType(t)}>{t}</button
			>
		{/each}
	</div>

	<!-- Filter Bar -->
	<form onsubmit={applyFilters} class="mb-6 grid grid-cols-1 gap-4 sm:grid-cols-4">
		<div>
			<input
				bind:value={searchInput}
				placeholder="Search title or number"
				class="focus:border-primary focus:ring-primary/40 w-full rounded-lg border border-gray-300 px-3 py-2 text-sm focus:ring-2"
			/>
		</div>
		<div>
			<input
				bind:value={statusInput}
				placeholder="Status contains..."
				class="focus:border-primary focus:ring-primary/40 w-full rounded-lg border border-gray-300 px-3 py-2 text-sm focus:ring-2"
			/>
		</div>
		<div>
			<select
				bind:value={yearInput}
				onchange={applyFilters}
				aria-label="Filter by year"
				class="focus:border-primary focus:ring-primary/40 w-full rounded-lg border border-gray-300 px-3 py-2 text-sm focus:ring-2"
			>
				<option value="">All Years</option>
				{#each years as y}
					<option value={y}>{y}</option>
				{/each}
			</select>
		</div>
		<div class="flex gap-2">
			<button
				class="bg-primary hover:bg-primary/90 rounded-lg px-4 py-2 text-sm font-medium text-white"
				onclick={applyFilters}>Apply</button
			>
			<button
				type="button"
				class="rounded-lg border border-gray-300 px-4 py-2 text-sm hover:bg-gray-50"
				onclick={() => {
					searchInput = '';
					statusInput = '';
					yearInput = '';
					applyFilters();
				}}>Reset</button
			>
		</div>
	</form>

	<!-- Active Year Indicator -->
	<p class="mb-2 text-sm text-gray-600">
		{#if activeYear === null}
			Showing legislation for <span class="font-semibold">all available years</span>.
		{:else}
			Showing legislation for year <span class="font-semibold">{activeYear}</span>.
		{/if}
	</p>

	<!-- Table -->
	<div class="overflow-hidden rounded-lg border border-gray-200 bg-white shadow-sm">
		<div class="overflow-x-auto">
			{#if activeType === TYPE.ACT}
				<table class="min-w-full divide-y divide-gray-200">
					<thead class="bg-gray-50 text-xs tracking-wider text-gray-600 uppercase">
						<tr>
							<th class="px-4 py-3 text-left">Act No.</th>
							<th class="px-4 py-3 text-left">Act Name</th>
							<th class="px-4 py-3 text-left">Date Gazetted</th>
							<th class="px-4 py-3 text-left">Gazette Details</th>
							<th class="px-4 py-3 text-left">Availability</th>
							<th class="px-4 py-3 text-left">KGS Publication</th>
							<th class="px-4 py-3 text-left">Comments / Amended</th>
							<th class="px-4 py-3 text-left">Commencement</th>
							<th class="px-4 py-3 text-left">Assent</th>
							<th class="px-4 py-3 text-left">Pagination</th>
							<th class="px-4 py-3 text-left">Status</th>
							<th class="px-4 py-3 text-left">Uploaded</th>
						</tr>
					</thead>
					<tbody class="divide-y divide-gray-100 text-sm">
						{#if legislations.length === 0}
							<tr><td colspan="12" class="px-4 py-6 text-center text-gray-500">No legislation found.</td></tr>
						{/if}
						{#each legislations as l}
							<tr class="hover:bg-gray-50">
								<td class="px-4 py-2 font-medium">{l.number || '—'}</td>
								<td class="max-w-[260px] truncate px-4 py-2" title={l.title}>{l.title || '—'}</td>
								<td class="px-4 py-2">{formatDate(l.dateGazetted)}</td>
								<td class="max-w-[220px] truncate px-4 py-2" title={l.gazetteDetails}>{l.gazetteDetails || '—'}</td
								>
								<td class="px-4 py-2">{l.availability || '—'}</td>
								<td class="px-4 py-2">{formatDate(l.kgsPublicationAt)}</td>
								<td class="max-w-[200px] truncate px-4 py-2" title={l.revocationsAmendments || l.comments}
									>{l.revocationsAmendments || l.comments || '—'}</td
								>
								<td class="px-4 py-2">{formatDate(l.commencementAt)}</td>
								<td class="px-4 py-2">{formatDate(l.assentAt)}</td>
								<td class="px-4 py-2">{l.pagination || '—'}</td>
								<td class="px-4 py-2">{l.statusOnDatabase || '—'}</td>
								<td class="px-4 py-2">{formatDate(l.uploadedAt)}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			{:else if activeType === TYPE.SUBLEG}
				<table class="min-w-full divide-y divide-gray-200">
					<thead class="bg-gray-50 text-xs tracking-wider text-gray-600 uppercase">
						<tr>
							<th class="px-4 py-3 text-left">L.N No.</th>
							<th class="px-4 py-3 text-left">Legal Notice Name</th>
							<th class="px-4 py-3 text-left">Date Gazetted</th>
							<th class="px-4 py-3 text-left">Gazette Details</th>
							<th class="px-4 py-3 text-left">Gazette Supp No.</th>
							<th class="px-4 py-3 text-left">Availability</th>
							<th class="px-4 py-3 text-left">KGS Publication</th>
							<th class="px-4 py-3 text-left">Commencement</th>
							<th class="px-4 py-3 text-left">Revocations / Amendments</th>
							<th class="px-4 py-3 text-left">Pagination</th>
							<th class="px-4 py-3 text-left">Status</th>
							<th class="px-4 py-3 text-left">Uploaded</th>
						</tr>
					</thead>
					<tbody class="divide-y divide-gray-100 text-sm">
						{#if legislations.length === 0}
							<tr><td colspan="12" class="px-4 py-6 text-center text-gray-500">No legislation found.</td></tr>
						{/if}
						{#each legislations as l}
							<tr class="hover:bg-gray-50">
								<td class="px-4 py-2 font-medium">{l.number || '—'}</td>
								<td class="max-w-[260px] truncate px-4 py-2" title={l.title}>{l.title || '—'}</td>
								<td class="px-4 py-2">{formatDate(l.dateGazetted)}</td>
								<td class="max-w-[220px] truncate px-4 py-2" title={l.gazetteDetails}>{l.gazetteDetails || '—'}</td
								>
								<td class="px-4 py-2">{l.kenyaGazetteSuppNo || '—'}</td>
								<td class="px-4 py-2">{l.availability || '—'}</td>
								<td class="px-4 py-2">{formatDate(l.kgsPublicationAt)}</td>
								<td class="px-4 py-2">{formatDate(l.commencementAt)}</td>
								<td class="max-w-[200px] truncate px-4 py-2" title={l.revocationsAmendments}
									>{l.revocationsAmendments || '—'}</td
								>
								<td class="px-4 py-2">{l.pagination || '—'}</td>
								<td class="px-4 py-2">{l.statusOnDatabase || '—'}</td>
								<td class="px-4 py-2">{formatDate(l.uploadedAt)}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			{:else if activeType === TYPE.CORRIGENDA}
				<table class="min-w-full divide-y divide-gray-200">
					<thead class="bg-gray-50 text-xs tracking-wider text-gray-600 uppercase">
						<tr>
							<th class="px-4 py-3 text-left">Corrigenda No.</th>
							<th class="px-4 py-3 text-left">Kenya Gazette Supp No.</th>
							<th class="px-4 py-3 text-left">Date Gazetted</th>
							<th class="px-4 py-3 text-left">Availability</th>
							<th class="px-4 py-3 text-left">Comments / Amended</th>
							<th class="px-4 py-3 text-left">Commencement</th>
							<th class="px-4 py-3 text-left">Pagination</th>
							<th class="px-4 py-3 text-left">Status</th>
							<th class="px-4 py-3 text-left">Uploaded</th>
						</tr>
					</thead>
					<tbody class="divide-y divide-gray-100 text-sm">
						{#if legislations.length === 0}
							<tr><td colspan="9" class="px-4 py-6 text-center text-gray-500">No legislation found.</td></tr>
						{/if}
						{#each legislations as l}
							<tr class="hover:bg-gray-50">
								<td class="px-4 py-2 font-medium">{l.number || '—'}</td>
								<td class="px-4 py-2">{l.kenyaGazetteSuppNo || '—'}</td>
								<td class="px-4 py-2">{formatDate(l.dateGazetted)}</td>
								<td class="px-4 py-2">{l.availability || '—'}</td>
								<td class="max-w-[200px] truncate px-4 py-2" title={l.revocationsAmendments || l.comments}
									>{l.revocationsAmendments || l.comments || '—'}</td
								>
								<td class="px-4 py-2">{formatDate(l.commencementAt)}</td>
								<td class="px-4 py-2">{l.pagination || '—'}</td>
								<td class="px-4 py-2">{l.statusOnDatabase || '—'}</td>
								<td class="px-4 py-2">{formatDate(l.uploadedAt)}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			{:else}
				<!-- Default (All types) -->
				<table class="min-w-full divide-y divide-gray-200">
					<thead class="bg-gray-50 text-xs tracking-wider text-gray-600 uppercase">
						<tr>
							{#if activeYear === null}
								<th class="px-4 py-3 text-left">Year</th>
							{/if}
							<th class="px-4 py-3 text-left">Type</th>
							<th class="px-4 py-3 text-left">Number</th>
							<th class="px-4 py-3 text-left">Title</th>
							<th class="px-4 py-3 text-left">Status</th>
							<th class="px-4 py-3 text-left">Gazetted</th>
							<th class="px-4 py-3 text-left">Commencement</th>
						</tr>
					</thead>
					<tbody class="divide-y divide-gray-100 text-sm">
						{#if legislations.length === 0}
							<tr>
								<td colspan="7" class="px-4 py-6 text-center text-gray-500">No legislation found.</td>
							</tr>
						{/if}
						{#each legislations as l}
							<tr class="hover:bg-gray-50">
								{#if activeYear === null}
									<td class="px-4 py-2 font-medium text-gray-800">{l.year}</td>
								{/if}
								<td class="px-4 py-2">{l.type}</td>
								<td class="px-4 py-2">{l.number || '—'}</td>
								<td class="max-w-[340px] truncate px-4 py-2" title={l.title}>{l.title || '—'}</td>
								<td class="px-4 py-2">{l.statusOnDatabase || '—'}</td>
								<td class="px-4 py-2">{formatDate(l.dateGazetted)}</td>
								<td class="px-4 py-2">{formatDate(l.commencementAt)}</td>
							</tr>
						{/each}
					</tbody>
				</table>
			{/if}
		</div>
	</div>

	<!-- Pagination -->
	<div class="mt-6">
		<Pagination currentPage={page} {totalPages} onPageChange={(p) => changePage(p - page)} />
	</div>
</div>
