<script lang="ts">
	import { fade, fly } from 'svelte/transition';

	let gameState = $state<'start' | 'exploring' | 'kraken' | 'shark' | 'submarine' | 'end'>('start');
	let playerName = $state('');
	let showInput = $state(true);

	function startGame() {
		if (playerName.trim()) {
			gameState = 'exploring';
		}
	}

	function nextScene(scene: 'kraken' | 'shark' | 'submarine' | 'end') {
		gameState = scene;
	}

	function restart() {
		gameState = 'start';
		playerName = '';
		showInput = true;
	}
</script>

<svelte:head>
	<title>Petualangan Ikan di Laut Dalam</title>
</svelte:head>

<main>
	<div class="ocean-bg">
		<div class="bubbles">
			{#each Array(15) as _, i}
				<div class="bubble" style="left: {Math.random() * 100}%; animation-delay: {Math.random() * 5}s;"></div>
			{/each}
		</div>

		<div class="game-container">
			{#if gameState === 'start'}
				<div class="scene" in:fade={{ duration: 500 }}>
					<h1 class="title">🐟 Petualangan Ikan di Laut Dalam</h1>
					<div class="card">
						<p class="intro-text">
							Selamat datang, penjelajah laut! Kamu adalah seekor ikan kecil yang berani
							yang siap menjelajahi misteri samudra luas.
						</p>
						{#if showInput}
							<div class="input-group">
								<label for="playerName">Siapa namamu?</label>
								<input
									id="playerName"
									type="text"
									bind:value={playerName}
									placeholder="Masukkan nama ikan..."
									onkeydown={(e) => e.key === 'Enter' && startGame()}
								/>
							</div>
							<button class="btn-primary" onclick={startGame} disabled={!playerName.trim()}>
								Mulai Petualangan!
							</button>
						{/if}
					</div>
				</div>
			{/if}

			{#if gameState === 'exploring'}
				<div class="scene" in:fly={{ y: 50, duration: 600 }}>
					<div class="card">
						<h2>🌊 Eksplorasi Laut Dalam</h2>
						<p class="story-text">
							{playerName} berenang dengan semangat melewati terumbu karang yang indah.
							Cahaya matahari perlahan memudar saat kamu menyelam lebih dalam.
							Air semakin gelap dan dingin...
						</p>
						<p class="story-text">
							Tiba-tiba, kamu merasakan pergerakan besar di kejauhan.
							Bayangan raksasa muncul dari kegelapan!
						</p>
						<div class="fish-icon">🐠</div>
						<button class="btn-primary" onclick={() => nextScene('kraken')}>
							Lanjutkan →
						</button>
					</div>
				</div>
			{/if}

			{#if gameState === 'kraken'}
				<div class="scene" in:fly={{ y: 50, duration: 600 }}>
					<div class="card danger">
						<h2>🦑 Pertemuan dengan Kraken!</h2>
						<div class="monster-icon">🦑</div>
						<p class="story-text">
							Tentakel raksasa muncul dari kegelapan! Ini adalah Kraken legendaris!
							Makhluk mitos yang ditakuti oleh semua penghuni laut.
						</p>
						<p class="story-text">
							{playerName} dengan cepat berenang menghindari tentakel-tentakel yang bergerak.
							Kamu terlalu kecil dan cepat untuk ditangkap!
							Kraken tampak bingung saat kamu lolos dari cengkeramannya.
						</p>
						<p class="story-text">
							Dengan jantung berdebar, kamu terus berenang menjauhi Kraken...
						</p>
						<button class="btn-primary" onclick={() => nextScene('shark')}>
							Terus Berenang →
						</button>
					</div>
				</div>
			{/if}

			{#if gameState === 'shark'}
				<div class="scene" in:fly={{ y: 50, duration: 600 }}>
					<div class="card danger">
						<h2>🦈 Bahaya! Hiu Putih Besar!</h2>
						<div class="monster-icon">🦈</div>
						<p class="story-text">
							Belum sempat bernafas lega, {playerName} melihat siluet menakutkan di depan.
							Hiu putih besar dengan gigi tajam berenang mendekat!
						</p>
						<p class="story-text">
							Namun anehnya, hiu tersebut tidak menyerang. Dia hanya berenang melewatimu
							dengan tenang, seolah-olah sedang berpatroli di wilayahnya.
						</p>
						<p class="story-text">
							"Kamu ikan yang berani," gumam sang hiu. "Lanjutkan perjalananmu, ikan kecil."
						</p>
						<p class="story-text">
							{playerName} merasa lega dan terus berenang. Di kejauhan, kamu melihat
							cahaya aneh yang bergerak...
						</p>
						<button class="btn-primary" onclick={() => nextScene('submarine')}>
							Mendekati Cahaya →
						</button>
					</div>
				</div>
			{/if}

			{#if gameState === 'submarine'}
				<div class="scene" in:fly={{ y: 50, duration: 600 }}>
					<div class="card success">
						<h2>🚢 Kapal Selam Aufar!</h2>
						<div class="monster-icon">🚤</div>
						<p class="story-text">
							Cahaya itu ternyata berasal dari sebuah kapal selam yang megah!
							Di lambung kapal tertulis nama: "AUFAR EXPLORER"
						</p>
						<p class="story-text">
							Kapal selam itu dilengkapi dengan teknologi canggih dan jendela kaca besar.
							{playerName} berenang mendekat dan melihat seorang penjelajah bernama Aufar
							di dalam kapal, mencatat berbagai penemuan laut dalam.
						</p>
						<p class="story-text">
							Aufar melihatmu dan tersenyum. Dia mengambil foto {playerName} sebagai
							dokumentasi "Ikan Temberani yang Selamat dari Kraken dan Hiu!"
						</p>
						<p class="story-text">
							Kapal selam itu perlahan naik ke permukaan, dan {playerName} berenang
							mengikutinya menuju cahaya matahari. Petualanganmu telah selesai!
						</p>
						<div class="victory">🏆 PETUALANGAN SELESAI! 🏆</div>
						<button class="btn-primary" onclick={() => nextScene('end')}>
							Lihat Kesimpulan →
						</button>
					</div>
				</div>
			{/if}

			{#if gameState === 'end'}
				<div class="scene" in:fade={{ duration: 500 }}>
					<div class="card success">
						<h2>🎉 Selamat, {playerName}!</h2>
						<p class="story-text">
							Kamu telah menyelesaikan petualangan epik di laut dalam!
						</p>
						<div class="achievements">
							<h3>Pencapaian:</h3>
							<ul>
								<li>✅ Menjelajahi laut dalam</li>
								<li>✅ Bertemu dengan Kraken legendaris</li>
								<li>✅ Selamat dari Hiu Putih Besar</li>
								<li>✅ Menemukan Kapal Selam Aufar</li>
								<li>✅ Kembali dengan selamat!</li>
							</ul>
						</div>
						<button class="btn-primary" onclick={restart}>
							🔄 Mulai Petualangan Baru
						</button>
					</div>
				</div>
			{/if}
		</div>
	</div>
</main>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
		overflow-x: hidden;
	}

	main {
		min-height: 100vh;
		position: relative;
	}

	.ocean-bg {
		min-height: 100vh;
		background: linear-gradient(to bottom, 
			#001f3f 0%,
			#003366 30%,
			#004d73 60%,
			#006080 100%
		);
		position: relative;
		overflow: hidden;
	}

	.bubbles {
		position: absolute;
		width: 100%;
		height: 100%;
		pointer-events: none;
		z-index: 1;
	}

	.bubble {
		position: absolute;
		bottom: -50px;
		width: 20px;
		height: 20px;
		background: rgba(255, 255, 255, 0.1);
		border-radius: 50%;
		animation: rise 10s infinite ease-in;
	}

	@keyframes rise {
		to {
			bottom: 110%;
			opacity: 0;
		}
	}

	.game-container {
		position: relative;
		z-index: 2;
		min-height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 2rem;
	}

	.scene {
		width: 100%;
		max-width: 700px;
	}

	.title {
		color: white;
		text-align: center;
		font-size: 2.5rem;
		margin-bottom: 2rem;
		text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
		animation: float 3s ease-in-out infinite;
	}

	@keyframes float {
		0%, 100% { transform: translateY(0px); }
		50% { transform: translateY(-10px); }
	}

	.card {
		background: rgba(255, 255, 255, 0.95);
		border-radius: 20px;
		padding: 2.5rem;
		box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
		backdrop-filter: blur(10px);
	}

	.card.danger {
		background: rgba(255, 240, 240, 0.95);
		border: 3px solid #ff6b6b;
	}

	.card.success {
		background: rgba(240, 255, 240, 0.95);
		border: 3px solid #51cf66;
	}

	h2 {
		color: #001f3f;
		margin-top: 0;
		font-size: 2rem;
		text-align: center;
	}

	.intro-text, .story-text {
		font-size: 1.1rem;
		line-height: 1.8;
		color: #333;
		margin-bottom: 1.5rem;
	}

	.input-group {
		margin: 2rem 0;
	}

	.input-group label {
		display: block;
		font-size: 1.2rem;
		font-weight: bold;
		color: #001f3f;
		margin-bottom: 0.5rem;
	}

	.input-group input {
		width: 100%;
		padding: 1rem;
		font-size: 1.1rem;
		border: 2px solid #004d73;
		border-radius: 10px;
		box-sizing: border-box;
		transition: all 0.3s;
	}

	.input-group input:focus {
		outline: none;
		border-color: #006080;
		box-shadow: 0 0 10px rgba(0, 96, 128, 0.3);
	}

	.btn-primary {
		width: 100%;
		padding: 1rem 2rem;
		font-size: 1.2rem;
		font-weight: bold;
		color: white;
		background: linear-gradient(135deg, #006080, #004d73);
		border: none;
		border-radius: 10px;
		cursor: pointer;
		transition: all 0.3s;
		margin-top: 1rem;
	}

	.btn-primary:hover:not(:disabled) {
		transform: translateY(-2px);
		box-shadow: 0 6px 20px rgba(0, 96, 128, 0.4);
	}

	.btn-primary:active:not(:disabled) {
		transform: translateY(0);
	}

	.btn-primary:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	.fish-icon, .monster-icon {
		font-size: 5rem;
		text-align: center;
		margin: 2rem 0;
		animation: bounce 2s ease-in-out infinite;
	}

	@keyframes bounce {
		0%, 100% { transform: translateY(0); }
		50% { transform: translateY(-20px); }
	}

	.victory {
		font-size: 1.5rem;
		font-weight: bold;
		text-align: center;
		color: #2b8a3e;
		margin: 2rem 0;
		animation: pulse 1.5s ease-in-out infinite;
	}

	@keyframes pulse {
		0%, 100% { transform: scale(1); }
		50% { transform: scale(1.05); }
	}

	.achievements {
		margin: 2rem 0;
		padding: 1.5rem;
		background: rgba(255, 255, 255, 0.5);
		border-radius: 10px;
	}

	.achievements h3 {
		color: #001f3f;
		margin-top: 0;
	}

	.achievements ul {
		list-style: none;
		padding: 0;
	}

	.achievements li {
		font-size: 1.1rem;
		padding: 0.5rem 0;
		color: #2b8a3e;
		font-weight: 500;
	}

	@media (max-width: 768px) {
		.title {
			font-size: 1.8rem;
		}

		.card {
			padding: 1.5rem;
		}

		h2 {
			font-size: 1.5rem;
		}

		.intro-text, .story-text {
			font-size: 1rem;
		}

		.fish-icon, .monster-icon {
			font-size: 3rem;
		}
	}
</style>
