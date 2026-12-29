<script lang="ts">
	import { onMount, tick } from 'svelte';
	import { greetings } from '#lib/greetings.ts';

	

	let greeting = $state(greetings[0]);
	let boxEl = $state<HTMLElement | null>(null);
	let hostname = $state('alamat ini');
	let isPlenger = $state(false);

	onMount(() => {
		hostname = window.location.hostname;
		isPlenger = hostname === 'plenger.id' || hostname.endsWith('.plenger.id');
	});

	async function shuffle(): Promise<void> {
		const box = boxEl;
		const others = greetings.filter((text) => text !== greeting);
		const next = others[Math.floor(Math.random() * others.length)];
		if (!box) {
			greeting = next;
			return;
		}
		const oldHeight = box.offsetHeight;
		greeting = next;
		await tick();
		const newHeight = box.offsetHeight;
		if (newHeight === oldHeight) return;
		box.style.height = oldHeight + 'px';
		void box.offsetHeight;
		box.style.transition = 'height 0.45s ease';
		box.style.height = newHeight + 'px';
		window.setTimeout(() => {
			box.style.height = '';
			box.style.transition = '';
		}, 480);
	}
</script>

<svelte:head>
	<title>{isPlenger ? 'Alamat tanpa layanan · plenger.id' : 'Alamat tanpa layanan · rooty-default-page'}</title>
</svelte:head>

<svelte:window onclick={shuffle} />

<main>
	<p class="host-line">Kamu membuka <span class="hostname">{hostname}</span></p>
	<div class="greeting-box" bind:this={boxEl}>
		<h1 class="greeting">
			{#key greeting}
				<span class="greeting-text">{greeting}</span>
			{/key}
		</h1>
	</div>
	<p class="explain">
		Alamat ini belum punya layanan. Halaman ini hanya penanda untuk pengunjung yang sampai ke
		alamat tanpa tujuan.
	</p>
</main>

<footer>{isPlenger ? 'plenger.id' : 'rooty.id'}</footer>
