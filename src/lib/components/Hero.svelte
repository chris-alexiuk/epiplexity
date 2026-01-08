<script lang="ts">
	import { onMount } from 'svelte';

	let mounted = $state(false);

	onMount(() => {
		mounted = true;
	});
</script>

<section class="hero" class:mounted>
	<div class="hero-content">
		<div class="title-container">
			<h1 class="main-title">
				From <span class="highlight">Entropy</span> to <span class="highlight gradient">Epiplexity</span>
			</h1>
			<p class="subtitle">
				Rethinking Information for Computationally Bounded Intelligence
			</p>
		</div>

		<p class="description">
			Explore a revolutionary framework that distinguishes between random,
			unpredictable information and structured information extractable by
			computational observers.
		</p>

		<div class="scroll-indicator">
			<div class="mouse">
				<div class="wheel"></div>
			</div>
			<p>Scroll to explore</p>
		</div>
	</div>

	<div class="background-animation">
		<div class="circle circle-1"></div>
		<div class="circle circle-2"></div>
		<div class="circle circle-3"></div>
	</div>
</section>

<style>
	.hero {
		min-height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		position: relative;
		overflow: hidden;
		padding: 2rem;
	}

	.hero-content {
		max-width: 900px;
		text-align: center;
		position: relative;
		z-index: 2;
		opacity: 0;
		transform: translateY(30px);
		transition: all 1s ease;
	}

	.hero.mounted .hero-content {
		opacity: 1;
		transform: translateY(0);
	}

	.title-container {
		margin-bottom: 2rem;
	}

	.main-title {
		font-size: clamp(2.5rem, 6vw, 4.5rem);
		font-weight: 800;
		line-height: 1.2;
		margin: 0 0 1rem 0;
		letter-spacing: -2px;
	}

	.highlight {
		position: relative;
		color: #f093fb;
	}

	.highlight.gradient {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.subtitle {
		font-size: clamp(1.1rem, 2vw, 1.5rem);
		color: #a8b2d1;
		font-weight: 300;
		margin: 0;
		letter-spacing: 0.5px;
	}

	.description {
		font-size: clamp(1rem, 1.5vw, 1.2rem);
		line-height: 1.8;
		color: #8892b0;
		max-width: 700px;
		margin: 0 auto 3rem;
	}

	.scroll-indicator {
		margin-top: 4rem;
		opacity: 0.7;
		animation: fadeInOut 2s ease-in-out infinite;
	}

	.mouse {
		width: 30px;
		height: 50px;
		border: 2px solid #667eea;
		border-radius: 15px;
		margin: 0 auto 1rem;
		position: relative;
	}

	.wheel {
		width: 4px;
		height: 10px;
		background: #667eea;
		border-radius: 2px;
		position: absolute;
		top: 10px;
		left: 50%;
		transform: translateX(-50%);
		animation: scroll 2s ease-in-out infinite;
	}

	@keyframes scroll {
		0%, 100% {
			top: 10px;
			opacity: 1;
		}
		50% {
			top: 25px;
			opacity: 0.3;
		}
	}

	@keyframes fadeInOut {
		0%, 100% {
			opacity: 0.7;
		}
		50% {
			opacity: 0.3;
		}
	}

	.scroll-indicator p {
		font-size: 0.85rem;
		color: #667eea;
		letter-spacing: 2px;
		text-transform: uppercase;
	}

	.background-animation {
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		z-index: 1;
		overflow: hidden;
	}

	.circle {
		position: absolute;
		border-radius: 50%;
		background: radial-gradient(circle, rgba(102, 126, 234, 0.1) 0%, transparent 70%);
		animation: float 20s ease-in-out infinite;
	}

	.circle-1 {
		width: 400px;
		height: 400px;
		top: -100px;
		right: -100px;
		animation-delay: 0s;
	}

	.circle-2 {
		width: 600px;
		height: 600px;
		bottom: -200px;
		left: -200px;
		animation-delay: 5s;
		background: radial-gradient(circle, rgba(118, 75, 162, 0.08) 0%, transparent 70%);
	}

	.circle-3 {
		width: 300px;
		height: 300px;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		animation-delay: 10s;
	}

	@keyframes float {
		0%, 100% {
			transform: translate(0, 0) scale(1);
		}
		33% {
			transform: translate(30px, -30px) scale(1.1);
		}
		66% {
			transform: translate(-20px, 20px) scale(0.9);
		}
	}

	@media (max-width: 768px) {
		.hero {
			min-height: 90vh;
			padding: 1rem;
		}

		.circle {
			display: none;
		}
	}
</style>
