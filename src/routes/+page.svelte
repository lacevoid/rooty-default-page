<script lang="ts">
	import { onMount, tick } from 'svelte';

	const greetings: readonly string[] = [
		'Kamu sampai di alamat yang belum punya rumah.',
		'Alamat ini masih kosong. Kamu pengunjung pertama.',
		'Tidak ada halaman di sini. Hanya kamu dan alamat ini.',
		'Selamat datang di tempat yang belum jadi apa-apa.',
		'Alamat ini masih menunggu penghuni resminya.',
		'Kamu tersesat dengan cara yang sopan.',
		'Di sini belum ada apa-apa. Kecuali kamu.',
		'Alamat ini kosong. Terima kasih sudah mampir.',
		'Rumah untuk alamat ini belum dibangun. Kamu datang terlalu awal.',
		'Alamat ini sedang libur. Penghuninya belum ada.',
		'Tidak ada yang tinggal di sini. Maaf, hanya ada kamu.',
		'Kamu menemukan halaman paling kosong di internet hari ini.',
		'Alamat ini masih berupa ide. Idenya belum datang.',
		'Belum ada apa-apa di sini selain alamatnya sendiri.',
		'Kamu boleh mengintip. Isinya memang tidak ada.',
		'Alamat ini disimpan untuk nanti. Nantinya belum tiba.',
		'Tidak ada tuan rumah di sini. Kamu tamu pertama sekaligus terakhir.',
		'Halaman ini sengaja dikosongkan. Isinya sedang dipesan.',
		'Kamu membuka pintu yang belum punya rumah di belakangnya.',
		'Alamat ini masih dalam perjalanan menuju dirinya sendiri.',
		'Belum ada layanan di sini. Yang ada hanya ucapan ini.',
		'Kamu sampai sebelum alamat ini sempat dibangun.',
		'Tempat ini kosong, tapi ucapan selamat datangnya rajin.',
		'Tidak ada apa-apa di sini. Ucapan ini pun hampir tidak ada.',
		'Alamat ini belum ditempati. Kursi di sini masih kosong.',
		'Kamu pengunjung pertama. Rekornya langsung terpecahkan.',
		'Halaman ini menunggu seseorang. Ternyata orangnya kamu.',
		'Tidak ada isi. Hanya bingkai alamat dan ucapan basa-basi.',
		'Alamat ini belum punya tetangga. Kamu yang pertama menyapa.',
		'Kamu datang ke tempat yang pintunya belum dipasang.',
		'Isi alamat ini masih dalam pengiriman. Belum sampai.',
		'Alamat ini kosong seperti kulkas di akhir bulan.',
		'Tidak ada menu di sini. Dapur alamat ini belum dibangun.',
		'Kamu membaca ucapan dari alamat yang belum punya dapur.',
		'Alamat ini belum punya atap. Ucapannya saja yang berteduh.',
		'Tempat ini rapi karena tidak ada isinya sama sekali.',
		'Kamu tamu pertama di rumah yang denahnya masih digambar.',
		'Alamat ini belum punya lantai. Ucapan ini melayang saja.',
		'Tidak ada furnitur di sini. Hanya ucapan yang duduk manis.',
		'Kamu sampai di alamat yang masih berupa tanah kosong.',
		'Halaman ini kosong melompong. Ucapannya pun menggaung.',
		'Alamat ini belum punya penghuni. Kamu menyewa sebentar lewat mata.',
		'Tidak ada acara di sini. Tamunya saja yang datang.',
		'Kamu membuka alamat yang isinya masih di toko.',
		'Alamat ini belum punya nama jalan. Namanya pun belum ada.',
		'Tempat ini sunyi. Ucapan ini yang berisik sendiri.',
		'Kamu pengunjung pertama dan satu-satunya hari ini.',
		'Alamat ini masih dipesan. Paketnya belum dikirim.',
		'Tidak ada yang menunggu di sini. Kecuali ucapan ini.',
		'Halaman ini belum ada isinya. Isinya masih rencana.',
		'Kamu tiba di alamat yang baru saja selesai dibayangkan.',
		'Alamat ini kosong. Yang hangat hanya ucapannya.',
		'Tidak ada lampu di sini. Ucapan ini yang menyala.',
		'Kamu membaca pesan dari rumah yang belum dibangun.',
		'Alamat ini masih tahap fondasi. Ucapan ini cor-corannya.',
		'Tempat ini belum punya tetamu tetap. Kamu tamunya hari ini.',
		'Tidak ada apa-apa untuk dilihat. Lihat saja ucapan ini.',
		'Alamat ini disimpan di laci. Lacinya belum dibuat.',
		'Kamu sampai di halaman kosong paling rapi di alamat ini.',
		'Alamat ini belum punya jendela. Ucapan ini yang mengintip keluar.',
		'Tidak ada sinyal kehidupan di sini selain ucapan ini.',
		'Kamu pengunjung pertama sepanjang masa alamat ini.',
		'Alamat ini kosong sejak belum ada. Masih begitu sampai sekarang.',
		'Halaman ini menunggu isinya. Isinya menunggu kamu bosan.',
		'Tidak ada layanan di alamat ini. Ada ucapan sopan sebagai gantinya.',
		'Kamu membuka alamat yang baru saja dibuka olehmu sendiri.',
		'Alamat ini belum punya isi. Isinya hanya ucapan pembuka ini.',
		'Tempat ini diam. Ucapannya yang menyapa duluan.',
		'Kamu datang ke alamat yang masih dalam antrean dibangun.',
		'Alamat ini kosong tanpa tanda jasa. Ucapan ini tandanya.',
		'Tidak ada pesta di sini. Kamu datang tepat waktu untuk tidak ada apa-apa.',
		'Halaman ini sengaja sepi. Sepinya yang menampung kamu.',
		'Alamat ini belum punya daftar isi. Isinya ucapan ini saja.',
		'Kamu tersesat sampai ke alamat yang paling polos.',
		'Alamat ini belum dipanaskan. Ucapannya yang menghangatkan.',
		'Tidak ada yang bisa dibeli di sini. Ucapan ini bukan barang dagangan.',
		'Kamu mampir di alamat yang sedang tidak mampir ke mana pun.',
		'Halaman ini terbuka untuk umum. Umumnya belum tahu.',
		'Alamat ini kosong dan bangga akan kekosongannya.',
		'Tempat ini belum punya gosip. Ucapan ini gosip pertamanya.',
		'Kamu membaca ucapan dari alamat yang belum punya penulis.',
		'Alamat ini masih kosong. Ucapan kru di sini rajin berganti.',
		'Tidak ada dramanya di sini. Hanya ucapan yang berputar.',
		'Kamu pengunjung kesekian dari nol. Selamat datang.',
		'Alamat ini belum punya cerita. Ucapan ini bab pertamanya.',
		'Halaman ini menunggu tamu. Tamunya membaca ucapan ini.',
		'Alamat ini sepi seperti perpustakaan tanpa buku. Ucapan ini bukunya.',
		'Tidak ada yang menyambut selain ucapan ini yang menyambut.',
		'Kamu sampai sebelum alamat ini tahu namanya sendiri.',
		'Alamat ini kosong. Ucapan ini mengisinya dengan ramah.',
		'Tempat ini belum buka. Ucapannya sudah menyapa duluan.',
		'Kamu membuka halaman yang isinya masih dalam perjalanan pulang.',
		'Alamat ini belum punya penduduk. Ucapan ini penduduk pertamanya.',
		'Tidak ada apa-apa di sini selain harapan bahwa kamu betah.',
		'Halaman ini polos luar dalam. Ucapan ini polosnya yang paling sopan.',
		'Kamu tamu pertama di alamat yang belum punya ruang tamu.',
		'Alamat ini masih kosong. Ucapannya saja yang ramai berganti.',
		'Tempat ini tidak punya isi. Isinya digantikan ucapan ini.',
		'Kamu sudah jauh berjalan sampai ke alamat yang tidak punya tujuan.',
		'Barisan ucapan ini masih panjang. Alamatnya tetap kosong.'
	];

	let greeting = $state(greetings[0]);
	let boxEl = $state<HTMLElement | null>(null);
	let hostname = $state('alamat ini');

	onMount(() => {
		hostname = window.location.hostname;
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
	<title>Alamat tanpa layanan · rooty-default-page</title>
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

<footer>rooty.id</footer>
