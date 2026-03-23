<script lang="ts">
	import Sidebar from '$lib/Sidebar.svelte';
	import AddressForm from '$lib/AddressForm.svelte';
	import Note from '$lib/Note.svelte';
	import { stylePopover, styleButton, styleH1, styleH2, styleInput } from '$lib/styles';
	import PageHeader from '$lib/PageHeader.svelte';

	let { data } = $props();
</script>

<div class="{stylePopover} max-h-9/10" id="continue" popover>
	<h1 class="mb-8 text-center font-jua text-3xl text-text">Confirm</h1>
	<form action="?/placeOrder" method="POST">
		<AddressForm />
	</form>
</div>

<div class="fixed h-screen w-screen">
	<PageHeader title="Buy {data.item.name}?" />
</div>

<div class="flex h-screen w-screen items-center justify-center">
	<div class="flex gap-4 rounded-2xl border-4 border-[#8B81FF] bg-text p-12 shadow-xl">
		<img src={data.item.imageUrl} alt="item" class=" h-64" />
		<div class="flex flex-col justify-between font-jua text-light">
			<div>
				<h2 class="{styleH2} mb-4">{data.item.name}</h2>
				<p class="text-center font-zcool">{data.item.description}</p>
			</div>
			{#if data.user?.notesBalance && data.item.cost <= data.user?.notesBalance}
				<button class="{styleButton} w-full" popovertarget="continue"
					>Continue ({data.item.cost} notes)</button
				>
			{:else}
				<button class="{styleButton} w-full cursor-not-allowed text-accent-red!"
					>Too Expensive! ({data.item.cost} notes)</button
				>
			{/if}
		</div>
	</div>
</div>
