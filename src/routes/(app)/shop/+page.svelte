<script lang="ts">
	import Sidebar from '$lib/Sidebar.svelte';
	import Note from '$lib/Note.svelte';
	import { styleButton, styleH1, styleH2 } from '$lib/styles';
	import { onMount } from 'svelte';
	import PageHeader from '$lib/PageHeader.svelte';

	let shopItems: any[] = $state([]);

	let { data } = $props();

	onMount(() => {
		try {
			const cached = localStorage.getItem('shopItems');
			if (cached) shopItems = JSON.parse(cached);
		} catch {
			localStorage.removeItem('shopItems');
		}

		fetch('/api/shop')
			.then((r) => r.json())
			.then((data) => {
				shopItems = data;
				localStorage.setItem('shopItems', JSON.stringify(data));
			});
	});
</script>

<PageHeader title="Shop" subtitle="Spend your notes on goodies!">
	{#snippet description()}
		<div class="mr-8 flex h-full items-center justify-end text-right text-4xl">
			{data.user?.notesBalance} notes
		</div>
	{/snippet}
</PageHeader>

<div class="p-10">
	<a href="/shop/orders" class="{styleButton} mb-8 ml-auto block w-max">Your Orders</a>
	{#if shopItems.length > 0}
		<div class="mb-8 flex flex-wrap justify-center gap-8">
			{#each shopItems as item}
				<a
					href="/shop/{item.id}"
					class="hover-effect-shadow w-60 cursor-pointer rounded-2xl border-4 border-[#8B81FF] bg-text p-4 font-jua text-light"
				>
					<h2 class="{styleH2} mb-4 tracking-wide">{item.name}</h2>
					<img src={item.imageUrl} alt="item" class="w-full" />
					<p class="mt-4 text-center text-sm">{item.description}</p>
					<p class="text-center text-xl">{item.cost} notes</p>
				</a>
			{/each}
		</div>
	{:else}
		<p class="text-center font-gothic text-xl text-text">No items in store!</p>
	{/if}
</div>
