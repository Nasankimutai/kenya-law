<script lang="ts">
	import { onMount } from 'svelte';
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
	import { enhance } from '$app/forms';
	import { fade } from 'svelte/transition';
	import { getToastState } from '$lib/Toast.svelte';
	import Modal from '$lib/components/Modal.svelte';
	import Pagination from '$lib/components/Pagination.svelte';
	import ProductFilterSidebar from '$lib/components/ProductFilterSidebar.svelte';
	import { productSchema, type FormErrors, type ProductData } from '$lib/validations/validationSchemas.js';

	const { form, data } = $props();
	const products = $derived(data.products || []);
	const categories = $derived(data.categories || []);
	const currentPage = $derived(data.page || 1);
	const totalPages = $derived(data.totalPages || 1);
	const totalResults = $derived(data.totalResults || 0);

	let selectedCategories = $state<number[]>([]);
	let selectedYear = $state('all');
	let itemsPerPage = $state('12');
	let searchQuery = $state('');
	let sortBy = $state('newest');
	let isMobileFiltersOpen = $state(false);

	let showAddModal = $state(false);
	const toast = getToastState();

	const currentYear = new Date().getFullYear();
	const years = Array.from({ length: currentYear - 1960 + 1 }, (_, i) => currentYear - i);

	// Items per page options
	const itemsPerPageOptions = [
		{ value: '12', label: '12 records' },
		{ value: '24', label: '24 records' },
		{ value: '50', label: '50 records' },
		{ value: '100', label: '100 records' },
		{ value: '1000', label: '1000 records' }
	];

	// Reactive effect to sync state with URL parameters
	$effect(() => {
		const categoriesParam = page.url.searchParams.get('categories') || '';
		const newSelectedCategories = categoriesParam
			? categoriesParam
					.split(',')
					.map((id) => parseInt(id))
					.filter((id) => !isNaN(id))
			: [];
		const newSelectedYear = page.url.searchParams.get('year') || 'all';
		const newItemsPerPage = page.url.searchParams.get('limit') || '12';
		const newSearchQuery = page.url.searchParams.get('search') || '';
		const newSortBy = page.url.searchParams.get('sort') || 'newest';

		selectedCategories = newSelectedCategories;
		selectedYear = newSelectedYear;
		itemsPerPage = newItemsPerPage;
		searchQuery = newSearchQuery;
		sortBy = newSortBy;
	});

	function updateURL(
		categories: number[] = [],
		year: string = 'all',
		page: number = 1,
		limit: string = '12',
		search: string = '',
		sort: string = 'newest'
	) {
		const url = new URL(window.location.href);
		url.searchParams.set('categories', categories.join(','));
		url.searchParams.set('year', year);
		url.searchParams.set('page', page.toString());
		url.searchParams.set('limit', limit);
		url.searchParams.set('search', search);
		url.searchParams.set('sort', sort);
		return goto(url.toString(), { keepFocus: true });
	}

	function handleCategoryToggle(categoryId: number) {
		let newSelectedCategories;
		if (selectedCategories.includes(categoryId)) {
			newSelectedCategories = selectedCategories.filter((id) => id !== categoryId);
		} else {
			newSelectedCategories = [...selectedCategories, categoryId];
		}
		updateURL(newSelectedCategories, selectedYear, 1, itemsPerPage, searchQuery, sortBy); // Reset to page 1 when categories change
	}

	function handleYearChange(year: string) {
		updateURL(selectedCategories, year, 1, itemsPerPage, searchQuery, sortBy); // Reset to page 1 when year changes
	}

	function handlePageChange(page: number) {
		updateURL(selectedCategories, selectedYear, page, itemsPerPage, searchQuery, sortBy);
	}

	function handleItemsPerPageChange(limit: string) {
		updateURL(selectedCategories, selectedYear, 1, limit, searchQuery, sortBy); // Reset to page 1 when limit changes
	}

	function handleSortChange(sort: string) {
		updateURL(selectedCategories, selectedYear, 1, itemsPerPage, searchQuery, sort); // Reset to page 1 when sort changes
	}

	function clearFilters() {
		updateURL([], 'all', 1, '12', '', 'newest');
	}

	function handleSearch() {
		// When searching, reset to page 1 and set items per page to highest value (1000)
		updateURL(selectedCategories, selectedYear, 1, '1000', searchQuery, sortBy);
	}

	function toggleMobileFilters() {
		isMobileFiltersOpen = !isMobileFiltersOpen;
	}

	let name = $state(form?.data?.name);
	let description = $state(form?.data?.description || '');
	let price = $state(form?.data?.price);
	let quantity = $state(form?.data?.quantity);
	let serviceCode = $state(form?.data?.serviceCode);
	// Cast form?.data to any for flexible property access (server action returns dynamic shape)
	const formAny: any = form?.data || {};
	let author = $state(formAny.author);
	let citation = $state(formAny.citation || '');
	let isbn = $state(formAny.isbn || '');
	let pageCount = $state(formAny.pageCount);
	let publicationDateISO = $state(formAny.publicationDate);
	let selectedCategoriesModal = $state<{ id: number; name: string }[]>([]);
	const categoryIds = $derived(selectedCategoriesModal.map((c) => c.id));
	let publicationDate = $state(
		publicationDateISO ? new Date(publicationDateISO.toString()).getFullYear().toString() : ''
	);

	let formErrors = $state<FormErrors<ProductData>>(form?.errors || {});

	const getFieldError = (field: keyof FormErrors<ProductData>) => formErrors[field]?.[0] || '';

	// Validate a single field
	const validateField = <K extends keyof ProductData>(field: K, value: ProductData[K]) => {
		const fieldSchema = productSchema.shape[field];
		const result = fieldSchema.safeParse(value);
		formErrors[field] = result.success ? [] : result.error?.flatten().formErrors || [];
	};

	// Validate entire form on submit
	const validateAll = (formData: FormData) => {
		//@ts-ignore - FormData available at runtime
		const data = Object.fromEntries(formData.entries());
		// Convert string values to numbers for numeric fields
		const parsedData = {
			...data,
			price: data.price ? parseFloat(data.price as string) : undefined,
			quantity: data.quantity ? parseInt(data.quantity as string) : undefined,
			pageCount: data.pageCount ? parseInt(data.pageCount as string) : undefined,
			citation: data.citation ? data.citation : undefined,
			isbn: data.isbn ? data.isbn : undefined,
			categoryIds: selectedCategoriesModal.map((c) => c.id),
			publicationDate: data.publicationDate ? parseInt(data.publicationDate as string) : undefined
		};
		const result = productSchema.safeParse(parsedData);
		if (!result.success) {
			const errors = result.error.flatten().fieldErrors;
			formErrors = errors;
			return false;
		}

		return true;
	};

	// When the user selects a category from the dropdown
	function addCategory(event: Event) {
		const select = event.currentTarget as HTMLSelectElement;
		const selectedId = parseInt(select.value);

		if (!selectedId) return;
		// Prevent duplicate selections
		if (selectedCategoriesModal.find((c) => c.id === selectedId)) return;
		const cat = categories.find((c) => c.id === selectedId);
		if (cat) selectedCategoriesModal = [...selectedCategoriesModal, cat];

		// Reset select to default prompt
		select.value = '';

		validateField('categoryIds', categoryIds);
	}

	// When user clicks remove button
	function removeCategory(categoryId: number) {
		selectedCategoriesModal = selectedCategoriesModal.filter((c) => c.id !== categoryId);

		validateField('categoryIds', categoryIds);
	}

	const allowedExtensions = ['.jpg', '.jpeg', '.png', '.webp'];
</script>

<svelte:head>
	<title>Manage Products | Admin</title>
</svelte:head>

<div class="container mx-auto px-4 py-8">
	<div class="mb-8 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
		<div>
			<h1 class="text-3xl font-bold">Products Catalog</h1>
		</div>

		<div class="flex gap-4">
			<button
				onclick={() => (showAddModal = true)}
				class="bg-primary hover:bg-primary/90 cursor-pointer rounded-lg px-4 py-2 text-white"
			>
				Add Product
			</button>
		</div>
	</div>

	<div class="flex gap-8">
		<ProductFilterSidebar
			{categories}
			{selectedCategories}
			{selectedYear}
			{years}
			{isMobileFiltersOpen}
			onCategoryToggle={handleCategoryToggle}
			onYearChange={handleYearChange}
			onClearFilters={clearFilters}
			onToggleMobileFilters={toggleMobileFilters}
		/>

		<!-- Main Content -->
		<main class="flex-1">
			<!-- Search Box -->
			<div class="mb-6">
				<form
					onsubmit={(e) => {
						e.preventDefault();
						handleSearch();
					}}
					class="flex gap-2"
				>
					<div class="relative flex-1">
						<input
							type="text"
							placeholder="Search products..."
							bind:value={searchQuery}
							class="focus:border-primary focus:ring-primary/30 w-full rounded-lg border border-gray-300 px-4 py-2 pl-10 focus:ring-5 focus:outline-hidden"
						/>
						<i class="bi bi-search absolute top-1/2 left-3 -translate-y-1/2 text-gray-400"></i>
					</div>
					<button
						type="submit"
						class="bg-primary hover:bg-primary/90 rounded-lg px-6 py-2 text-white transition-colors"
					>
						Search
					</button>
					{#if searchQuery}
						<button
							type="button"
							onclick={() => {
								searchQuery = '';
								updateURL(selectedCategories, selectedYear, currentPage, '12', '', sortBy);
							}}
							class="rounded-lg bg-gray-100 px-4 py-2 text-gray-600 transition-colors hover:bg-gray-200"
						>
							Clear
						</button>
					{/if}
				</form>
			</div>

			<!-- Results Header -->
			<div class="mb-6 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
				<div class="flex items-center gap-4">
					<!-- Mobile Filter Toggle Button -->
					<button
						class="rounded-lg bg-gray-100 p-2 md:hidden"
						onclick={toggleMobileFilters}
						aria-label="Toggle filters"
					>
						<i class="bi bi-funnel text-sm"></i>
					</button>
					<span class="text-sm text-gray-600">{totalResults} results</span>
					{#if selectedCategories.length > 0 || selectedYear !== 'all' || page.url.searchParams.get('search')}
						<button class="text-primary hover:text-primary/80 text-sm underline" onclick={clearFilters}>
							Clear All Filters
						</button>
					{/if}
				</div>

				<!-- Controls Group - Show and Sort -->
				<div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:gap-4">
					<div class="flex items-center gap-2">
						<label for="items-per-page" class="text-sm whitespace-nowrap text-gray-600">Show:</label>
						<select
							id="items-per-page"
							bind:value={itemsPerPage}
							onchange={() => handleItemsPerPageChange(itemsPerPage)}
							class="focus:border-primary focus:ring-primary/30 min-w-[120px] rounded border border-gray-200 px-2 py-1 text-sm focus:ring-5 focus:outline-hidden"
						>
							{#each itemsPerPageOptions as option}
								<option value={option.value}>{option.label}</option>
							{/each}
						</select>
					</div>

					<div class="flex items-center gap-2">
						<label for="sort-by" class="text-sm whitespace-nowrap text-gray-600">Sort by:</label>
						<select
							id="sort-by"
							bind:value={sortBy}
							onchange={() => handleSortChange(sortBy)}
							class="focus:border-primary focus:ring-primary/30 min-w-[140px] rounded border border-gray-200 px-2 py-1 text-sm focus:ring-5 focus:outline-hidden"
						>
							<option value="newest">Newest First</option>
							<option value="price_asc">Price: Low to High</option>
							<option value="price_desc">Price: High to Low</option>
							<option value="name_asc">Name: A to Z</option>
						</select>
					</div>
				</div>
			</div>

			<!-- Products Grid -->
			<div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
				{#if products.length === 0}
					<div class="col-span-full text-center text-gray-500">No products found</div>
				{:else}
					{#each products as product (product.id)}
						<div class="group relative rounded-lg border bg-white p-4 shadow-sm transition-shadow hover:shadow-md">
							<div class="flex gap-4">
								<div class="h-32 w-32 shrink-0 overflow-hidden rounded-lg">
									<img
										src={product.Image[0]?.url || '/coat-of-arms.jpg'}
										alt={product.name}
										loading="lazy"
										class="h-full w-full object-cover"
									/>
								</div>

								<div class="grow">
									<div class="flex items-start justify-between">
										<div>
											<h3 class="font-semibold">{product.name}</h3>
											<p class="text-sm text-gray-600">Code: {product.serviceCode}</p>
											<p class="text-xs text-gray-500">Sort order: {product.sortOrder}</p>
										</div>
										<div class="flex gap-2">
											{#if product.isPublished}
												<span class="rounded-full bg-green-100 px-2 py-1 text-xs text-green-700"> Published </span>
											{:else}
												<span class="rounded-full bg-gray-100 px-2 py-1 text-xs text-gray-700"> Draft </span>
											{/if}
										</div>
									</div>

									<div class="mt-2 grid grid-cols-2 gap-2 text-sm">
										<div>
											<span class="text-gray-500">Price:</span>
											<span class="ml-1 font-medium">KES {product.price.toLocaleString()}</span>
										</div>
										<div>
											<span class="text-gray-500">Stock:</span>
											<span class="ml-1 font-medium">{product.quantity}</span>
										</div>
									</div>
								</div>
							</div>

							<a
								href={`/admin/product/${product.id}`}
								class="mt-4 inline-flex w-full items-center justify-center rounded-md bg-gray-100 px-3 py-2 text-sm text-gray-700 transition-colors hover:bg-gray-200"
							>
								Edit Product
							</a>
						</div>
					{/each}
				{/if}
			</div>

			<!-- Pagination -->
			<div class="mt-8">
				<Pagination {currentPage} {totalPages} onPageChange={handlePageChange} />
			</div>
		</main>
	</div>
</div>

<Modal bind:show={showAddModal} title="Add New Product" modalClass="max-w-7xl max-h-4/5">
	<form
		method="POST"
		enctype="multipart/form-data"
		class="space-y-4"
		use:enhance={({ formData, cancel }) => {
			formErrors = {};
			formData.delete('categoryIds');
			selectedCategoriesModal.forEach((c) => {
				formData.append('categoryIds', c.id.toString());
			});

			if (!validateAll(formData)) cancel();

			return async ({ update, result }) => {
				if (result.type === 'success') {
					// After product core data saved, if PDFs selected perform sequential uploads
					const productId = (result.data as any)?.product?.id;
					const filesInput = document.getElementById('pdfDocuments') as HTMLInputElement | null;
					if (productId && filesInput?.files && filesInput.files.length > 0) {
						for (const file of Array.from(filesInput.files)) {
							if (file.type !== 'application/pdf') continue; // extra safety
							const fd = new FormData();
							fd.append('file', file, file.name);
							try {
								const res = await fetch(`/api/product/${productId}/documents`, { method: 'POST', body: fd });
								if (!res.ok) {
									console.warn('PDF upload failed', await res.text());
								}
							} catch (e) {
								console.warn('PDF upload error', e);
							}
						}
					}
					toast.add('Success', 'Product added successfully', 'success', 2000);
					showAddModal = false;
					await update({ reset: true });
					selectedCategoriesModal = [];
					citation = '';
					isbn = '';
				} else if (result.type === 'failure') {
					formErrors = result.data?.errors || { _errors: ['Error adding product'] };
				}
				await update({ reset: false });
			};
		}}
	>
		{#if formErrors._errors}
			<div class="rounded-md bg-red-50 p-3 text-sm text-red-500">
				{formErrors._errors[0]}
			</div>
		{/if}

		<div class="grid grid-cols-1 gap-4 lg:grid-cols-2">
			<!-- Book Title -->
			<div class="space-y-2">
				<label for="name" class="text-sm font-medium text-gray-700">Book Title</label>
				<input
					type="text"
					id="name"
					name="name"
					class={{
						'w-full rounded-sm border-2 p-2': true,
						'border-red-500': !!getFieldError('name'),
						'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
					}}
					bind:value={name}
					aria-invalid={!!getFieldError('name')}
					aria-describedby={getFieldError('name') ? 'name-error' : undefined}
					onkeyup={(e) => validateField('name', e.currentTarget.value)}
					placeholder="e.g., The Constitution of Kenya"
				/>
				{#if getFieldError('name')}
					<p id="name-error" class="mt-1 text-xs text-red-600" transition:fade>
						{getFieldError('name')}
					</p>
				{/if}
			</div>

			<!-- Price -->
			<div class="space-y-2">
				<label for="price" class="text-sm font-medium text-gray-700">Price (KES)</label>
				<input
					type="number"
					id="price"
					name="price"
					class={{
						'w-full rounded-sm border-2 p-2': true,
						'border-red-500': !!getFieldError('price'),
						'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
					}}
					bind:value={price}
					aria-invalid={!!getFieldError('price')}
					aria-describedby={getFieldError('price') ? 'price-error' : undefined}
					onkeyup={(e) => validateField('price', parseFloat(e.currentTarget.value))}
					min="0"
					placeholder="1500"
					required
				/>
				{#if getFieldError('price')}
					<p id="price-error" class="mt-1 text-xs text-red-600" transition:fade>
						{getFieldError('price')}
					</p>
				{/if}
			</div>

			<!-- Quantity -->
			<div class="space-y-2">
				<label for="quantity" class="text-sm font-medium text-gray-700">Quantity</label>
				<input
					type="number"
					id="quantity"
					name="quantity"
					class={{
						'w-full rounded-sm border-2 p-2': true,
						'border-red-500': !!getFieldError('quantity'),
						'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
					}}
					bind:value={quantity}
					aria-invalid={!!getFieldError('quantity')}
					aria-describedby={getFieldError('quantity') ? 'quantity-error' : undefined}
					onkeyup={(e) => validateField('quantity', parseInt(e.currentTarget.value))}
					min="0"
					placeholder="e.g., 100"
					required
				/>
				{#if getFieldError('quantity')}
					<p id="quantity-error" class="mt-1 text-xs text-red-600" transition:fade>
						{getFieldError('quantity')}
					</p>
				{/if}
			</div>

			<!-- Author -->
			<div class="space-y-2">
				<label for="author" class="text-sm font-medium text-gray-700">Author</label>
				<input
					type="text"
					id="author"
					name="author"
					class={{
						'w-full rounded-sm border-2 p-2': true,
						'border-red-500': !!getFieldError('author'),
						'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
					}}
					bind:value={author}
					aria-invalid={!!getFieldError('author')}
					aria-describedby={getFieldError('author') ? 'author-error' : undefined}
					onkeyup={(e) => validateField('author', e.currentTarget.value)}
					placeholder="National Council for Law Reporting (Kenya Law)."
					required
				/>
				{#if getFieldError('author')}
					<p id="author-error" class="mt-1 text-xs text-red-600" transition:fade>
						{getFieldError('author')}
					</p>
				{/if}
			</div>

			<!-- Citation -->
			<div class="space-y-2">
				<label for="citation" class="text-sm font-medium text-gray-700"
					>Citation <span class="text-gray-500">(optional)</span></label
				>
				<input
					type="text"
					id="citation"
					name="citation"
					class={{
						'w-full rounded-sm border-2 p-2': true,
						'border-red-500': !!getFieldError('citation'),
						'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
					}}
					bind:value={citation}
					aria-invalid={!!getFieldError('citation')}
					aria-describedby={getFieldError('citation') ? 'citation-error' : undefined}
					onkeyup={(e) => validateField('citation', e.currentTarget.value)}
					placeholder=""
				/>
				{#if getFieldError('citation')}
					<p id="citation-error" class="mt-1 text-xs text-red-600" transition:fade>
						{getFieldError('citation')}
					</p>
				{/if}
			</div>

			<!-- ISBN -->
			<div class="space-y-2">
				<label for="isbn" class="text-sm font-medium text-gray-700"
					>ISBN <span class="text-gray-500">(optional)</span></label
				>
				<input
					type="text"
					id="isbn"
					name="isbn"
					class={{
						'w-full rounded-sm border-2 p-2': true,
						'border-red-500': !!getFieldError('isbn'),
						'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
					}}
					bind:value={isbn}
					aria-invalid={!!getFieldError('isbn')}
					aria-describedby={getFieldError('isbn') ? 'isbn-error' : undefined}
					onkeyup={(e) => validateField('isbn', e.currentTarget.value)}
					placeholder="978-0-123456-78-9"
				/>
				{#if getFieldError('isbn')}
					<p id="isbn-error" class="mt-1 text-xs text-red-600" transition:fade>
						{getFieldError('isbn')}
					</p>
				{/if}
			</div>

			<!-- Page Count -->
			<div class="space-y-2">
				<label for="pageCount" class="text-sm font-medium text-gray-700">Page Count</label>
				<input
					type="number"
					id="pageCount"
					name="pageCount"
					class={{
						'w-full rounded-sm border-2 p-2': true,
						'border-red-500': !!getFieldError('pageCount'),
						'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
					}}
					bind:value={pageCount}
					aria-invalid={!!getFieldError('pageCount')}
					aria-describedby={getFieldError('pageCount') ? 'pageCount-error' : undefined}
					onkeyup={(e) => validateField('pageCount', parseInt(e.currentTarget.value))}
					min="0"
					placeholder="e.g., 250"
					required
				/>
				{#if getFieldError('pageCount')}
					<p id="pageCount-error" class="mt-1 text-xs text-red-600" transition:fade>
						{getFieldError('pageCount')}
					</p>
				{/if}
			</div>

			<!-- Publication Date -->
			<div class="space-y-2">
				<label for="publicationDate" class="text-sm font-medium text-gray-700">Publication Year</label>
				<input
					type="number"
					id="publicationDate"
					name="publicationDate"
					class={{
						'w-full rounded-sm border-2 p-2': true,
						'border-red-500': !!getFieldError('publicationDate'),
						'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
					}}
					bind:value={publicationDate}
					aria-invalid={!!getFieldError('publicationDate')}
					aria-describedby={getFieldError('publicationDate') ? 'publicationDate-error' : undefined}
					onkeyup={({ currentTarget: { value } }) => validateField('publicationDate', parseInt(value))}
					placeholder="e.g., 2024"
					min="1900"
					max="2030"
					required
				/>
				{#if getFieldError('publicationDate')}
					<p id="publicationDate-error" class="mt-1 text-xs text-red-600" transition:fade>
						{getFieldError('publicationDate')}
					</p>
				{/if}
			</div>
		</div>

		<!-- Full width items -->
		<div class="space-y-2">
			<label for="description" class="text-sm font-medium text-gray-700">Description</label>
			<textarea
				id="description"
				name="description"
				class={{
					'w-full rounded-sm border-2 p-2': true,
					'border-red-500': !!getFieldError('description'),
					'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
				}}
				bind:value={description}
				aria-invalid={!!getFieldError('description')}
				aria-describedby={getFieldError('description') ? 'description-error' : undefined}
				onkeyup={(e) => validateField('description', e.currentTarget.value)}
				placeholder="Enter a detailed description of the book"
				required
				rows="3"
			></textarea>
			{#if getFieldError('description')}
				<p id="description-error" class="mt-1 text-xs text-red-600" transition:fade>
					{getFieldError('description')}
				</p>
			{/if}
		</div>

		<div class="space-y-2">
			<label for="categories" class="text-sm font-medium text-gray-700">Select Categories</label>
			<select
				name="categoryIds"
				class={{
					'w-full rounded-sm border-2 p-2': true,
					'border-red-500': !!getFieldError('categoryIds'),
					'focus:border-primary focus:ring-primary focus:ring-1 focus:outline-hidden': true
				}}
				onchange={addCategory}
				aria-invalid={!!getFieldError('categoryIds')}
				aria-describedby={getFieldError('categoryIds') ? 'categories-error' : undefined}
			>
				<option value="">--</option>
				{#each categories as category (category.id)}
					{#if !selectedCategoriesModal.find((c) => c.id === category.id)}
						<option value={category.id}>{category.name}</option>
					{/if}
				{/each}
			</select>

			{#if getFieldError('categoryIds')}
				<p id="categories-error" class="mt-1 text-xs text-red-600" transition:fade>
					{getFieldError('categoryIds')}
				</p>
			{/if}

			<div class="flex flex-wrap gap-2">
				{#if selectedCategoriesModal.length === 0}
					<p class="text-sm text-gray-500">No categories selected</p>
				{:else}
					{#each selectedCategoriesModal as category (category.id)}
						<div
							class="flex items-center gap-2 rounded-md bg-gray-100 px-3 py-1"
							in:fade={{ duration: 100 }}
							out:fade={{ duration: 50 }}
						>
							<span class="text-sm">{category.name}</span>
							<button
								type="button"
								class="text-gray-500 hover:text-gray-700"
								onclick={() => removeCategory(category.id)}
							>
								x
							</button>
						</div>
					{/each}
				{/if}
			</div>
		</div>

		<div class="space-y-2">
			<label for="image" class="text-sm font-medium text-gray-700">Book Cover</label>
			<input
				type="file"
				id="image"
				name="image"
				accept={allowedExtensions.join(',')}
				class="focus:border-primary focus:ring-primary w-full rounded-md border border-gray-300 p-2 focus:ring-1 focus:outline-hidden"
			/>
			<p class="text-xs text-gray-500">
				Accepted formats: {allowedExtensions.join(', ')}
			</p>
		</div>

		<!-- PDF Documents (optional) -->
		<div class="space-y-2">
			<label for="pdfDocuments" class="text-sm font-medium text-gray-700"
				>Attach PDF Documents <span class="text-gray-500">(optional)</span></label
			>
			<input
				id="pdfDocuments"
				type="file"
				multiple
				accept="application/pdf"
				class="focus:border-primary focus:ring-primary w-full rounded-md border border-dashed border-gray-300 p-2 focus:ring-1 focus:outline-hidden"
				aria-describedby="pdf-help"
			/>
			<p id="pdf-help" class="text-xs text-gray-500">You may select multiple PDF files (max 25MB each).</p>
		</div>

		<button
			type="submit"
			class="bg-primary hover:bg-primary/90 mt-4 w-full cursor-pointer rounded-md px-4 py-2 text-white transition-colors"
		>
			Add Book
		</button>
	</form>
</Modal>
