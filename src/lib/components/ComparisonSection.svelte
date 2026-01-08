<script lang="ts">
	import { onMount } from 'svelte';

	let visible = $state(false);
	let activeComparison = $state<'prng' | 'natural'>('prng');

	const comparisons = {
		prng: {
			title: 'Cryptographic PRNG Output',
			entropy: 0.01,
			epiplexity: 0.99,
			entropyLabel: 'Time-Bounded Entropy: ~0%',
			epiplexityLabel: 'Epiplexity: ~100%',
			description:
				'PRNG output appears random to bounded observers but contains maximal structure (can be regenerated from seed). Almost pure epiplexity.',
			icon: '🔐'
		},
		natural: {
			title: 'Natural Data (Images, Text)',
			entropy: 0.3,
			epiplexity: 0.7,
			entropyLabel: 'Time-Bounded Entropy: ~30%',
			epiplexityLabel: 'Epiplexity: ~70%',
			description:
				'Natural data contains both irreducible randomness and extractable patterns. Mix of epiplexity and entropy.',
			icon: '🌍'
		}
	};

	onMount(() => {
		const observer = new IntersectionObserver(
			(entries) => {
				entries.forEach((entry) => {
					if (entry.isIntersecting) {
						visible = true;
					}
				});
			},
			{ threshold: 0.2 }
		);

		const section = document.getElementById('comparison');
		if (section) observer.observe(section);

		return () => observer.disconnect();
	});
</script>

<section class="comparison-section" class:visible>
	<div class="container">
		<h2 class="section-title">Epiplexity vs Entropy</h2>
		<p class="section-subtitle">
			Understanding the fundamental difference between structural information and random information
		</p>

		<div class="comparison-toggles">
			<button
				class="toggle-btn"
				class:active={activeComparison === 'prng'}
				onclick={() => (activeComparison = 'prng')}
			>
				🔐 CSPRNG Output
			</button>
			<button
				class="toggle-btn"
				class:active={activeComparison === 'natural'}
				onclick={() => (activeComparison = 'natural')}
			>
				🌍 Natural Data
			</button>
		</div>

		{#each Object.entries(comparisons) as [key, comp]}
			{#if activeComparison === key}
				<div class="comparison-card" key={key}>
					<h3 class="comparison-title">
						<span class="icon">{comp.icon}</span>
						{comp.title}
					</h3>

					<div class="visualization">
						<div class="info-bar">
							<div class="epiplexity-bar" style="width: {comp.epiplexity * 100}%">
								<span class="bar-label">Epiplexity</span>
							</div>
							<div class="entropy-bar" style="width: {comp.entropy * 100}%">
								<span class="bar-label">Entropy</span>
							</div>
						</div>

						<div class="legend">
							<div class="legend-item">
								<div class="legend-color epiplexity-color"></div>
								<span>{comp.epiplexityLabel}</span>
							</div>
							<div class="legend-item">
								<div class="legend-color entropy-color"></div>
								<span>{comp.entropyLabel}</span>
							</div>
						</div>
					</div>

					<p class="description">{comp.description}</p>
				</div>
			{/if}
		{/each}

		<div class="key-differences">
			<h3>Key Differences</h3>

			<div class="differences-grid">
				<div class="difference-card">
					<h4>
						<span class="icon">🧩</span>
						Epiplexity
					</h4>
					<ul>
						<li>Extractable patterns and structure</li>
						<li>Can be created by computation</li>
						<li>Reducible through learning</li>
						<li>Order-dependent</li>
						<li>Exploitable for compression/prediction</li>
					</ul>
				</div>

				<div class="difference-card">
					<h4>
						<span class="icon">🎲</span>
						Time-Bounded Entropy
					</h4>
					<ul>
						<li>Irreducible randomness</li>
						<li>Cannot be created deterministically</li>
						<li>Incompressible to bounded observers</li>
						<li>Order-independent</li>
						<li>Appears random, unpredictable</li>
					</ul>
				</div>
			</div>
		</div>

		<div class="formula-section">
			<h3>The Fundamental Equation</h3>
			<div class="equation">
				<div class="equation-part">
					<span class="term total">Total Information</span>
					<span class="operator">=</span>
					<span class="term epiplexity">Epiplexity</span>
					<span class="operator">+</span>
					<span class="term entropy">Time-Bounded Entropy</span>
				</div>
			</div>
			<p class="equation-explanation">
				This decomposition reveals the dual nature of information: structural patterns we can extract
				versus irreducible randomness we cannot.
			</p>
		</div>
	</div>
</section>

<style>
	.comparison-section {
		padding: 6rem 2rem;
		background: linear-gradient(180deg, rgba(26, 31, 58, 0.5) 0%, rgba(10, 14, 39, 0.8) 100%);
		opacity: 0;
		transform: translateY(50px);
		transition: all 0.8s ease;
	}

	.comparison-section.visible {
		opacity: 1;
		transform: translateY(0);
	}

	.container {
		max-width: 1200px;
		margin: 0 auto;
	}

	.section-title {
		font-size: clamp(2rem, 4vw, 3rem);
		font-weight: 700;
		text-align: center;
		margin-bottom: 1rem;
		background: linear-gradient(135deg, #667eea 0%, #f093fb 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.section-subtitle {
		text-align: center;
		color: #8892b0;
		font-size: 1.1rem;
		margin-bottom: 3rem;
		max-width: 700px;
		margin-left: auto;
		margin-right: auto;
	}

	.comparison-toggles {
		display: flex;
		justify-content: center;
		gap: 1rem;
		margin-bottom: 3rem;
	}

	.toggle-btn {
		background: rgba(102, 126, 234, 0.1);
		border: 2px solid rgba(102, 126, 234, 0.3);
		color: #a8b2d1;
		padding: 1rem 2rem;
		border-radius: 12px;
		font-size: 1.1rem;
		cursor: pointer;
		transition: all 0.3s ease;
	}

	.toggle-btn:hover {
		border-color: rgba(102, 126, 234, 0.5);
		background: rgba(102, 126, 234, 0.15);
		transform: translateY(-2px);
	}

	.toggle-btn.active {
		background: linear-gradient(135deg, rgba(102, 126, 234, 0.3) 0%, rgba(118, 75, 162, 0.3) 100%);
		border-color: #667eea;
		color: #e0e6ed;
	}

	.comparison-card {
		background: rgba(10, 14, 39, 0.6);
		border: 1px solid rgba(102, 126, 234, 0.3);
		border-radius: 16px;
		padding: 3rem;
		margin-bottom: 4rem;
		animation: fadeIn 0.5s ease;
	}

	@keyframes fadeIn {
		from {
			opacity: 0;
			transform: translateY(20px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	.comparison-title {
		font-size: 2rem;
		color: #f093fb;
		margin: 0 0 2rem 0;
		display: flex;
		align-items: center;
		gap: 1rem;
	}

	.comparison-title .icon {
		font-size: 2.5rem;
	}

	.visualization {
		margin: 3rem 0;
	}

	.info-bar {
		height: 80px;
		background: rgba(0, 0, 0, 0.4);
		border-radius: 12px;
		display: flex;
		overflow: hidden;
		border: 2px solid rgba(102, 126, 234, 0.2);
	}

	.epiplexity-bar,
	.entropy-bar {
		display: flex;
		align-items: center;
		justify-content: center;
		transition: all 1s ease;
		position: relative;
	}

	.epiplexity-bar {
		background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
	}

	.entropy-bar {
		background: linear-gradient(90deg, #f093fb 0%, #f5576c 100%);
	}

	.bar-label {
		color: white;
		font-weight: 600;
		font-size: 1.1rem;
		text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
	}

	.legend {
		display: flex;
		justify-content: center;
		gap: 3rem;
		margin-top: 2rem;
	}

	.legend-item {
		display: flex;
		align-items: center;
		gap: 1rem;
	}

	.legend-color {
		width: 40px;
		height: 20px;
		border-radius: 4px;
	}

	.epiplexity-color {
		background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
	}

	.entropy-color {
		background: linear-gradient(90deg, #f093fb 0%, #f5576c 100%);
	}

	.description {
		font-size: 1.15rem;
		line-height: 1.7;
		color: #a8b2d1;
		text-align: center;
		margin-top: 2rem;
	}

	.key-differences {
		margin: 4rem 0;
	}

	.key-differences h3 {
		font-size: 2rem;
		color: #667eea;
		text-align: center;
		margin-bottom: 2rem;
	}

	.differences-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
		gap: 2rem;
	}

	.difference-card {
		background: rgba(102, 126, 234, 0.05);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 12px;
		padding: 2rem;
	}

	.difference-card h4 {
		font-size: 1.5rem;
		margin: 0 0 1.5rem 0;
		color: #f093fb;
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.difference-card ul {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.difference-card li {
		padding: 0.75rem 0;
		border-bottom: 1px solid rgba(102, 126, 234, 0.1);
		color: #a8b2d1;
		line-height: 1.5;
	}

	.difference-card li:last-child {
		border-bottom: none;
	}

	.difference-card li::before {
		content: '→';
		color: #667eea;
		margin-right: 0.75rem;
		font-weight: bold;
	}

	.formula-section {
		background: linear-gradient(135deg, rgba(102, 126, 234, 0.15) 0%, rgba(118, 75, 162, 0.15) 100%);
		border: 2px solid rgba(102, 126, 234, 0.3);
		border-radius: 16px;
		padding: 3rem;
		text-align: center;
	}

	.formula-section h3 {
		font-size: 2rem;
		color: #667eea;
		margin: 0 0 2rem 0;
	}

	.equation {
		margin: 2rem 0;
	}

	.equation-part {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 1.5rem;
		flex-wrap: wrap;
		font-size: 1.3rem;
	}

	.term {
		padding: 1rem 1.5rem;
		border-radius: 8px;
		font-weight: 600;
	}

	.term.total {
		background: rgba(224, 230, 237, 0.1);
		color: #e0e6ed;
	}

	.term.epiplexity {
		background: linear-gradient(135deg, rgba(102, 126, 234, 0.3) 0%, rgba(118, 75, 162, 0.3) 100%);
		color: #667eea;
	}

	.term.entropy {
		background: linear-gradient(135deg, rgba(240, 147, 251, 0.3) 0%, rgba(245, 87, 108, 0.3) 100%);
		color: #f093fb;
	}

	.operator {
		color: #8892b0;
		font-size: 1.5rem;
		font-weight: 300;
	}

	.equation-explanation {
		margin-top: 2rem;
		font-size: 1.1rem;
		color: #a8b2d1;
		line-height: 1.7;
		max-width: 700px;
		margin-left: auto;
		margin-right: auto;
	}

	@media (max-width: 768px) {
		.comparison-section {
			padding: 4rem 1rem;
		}

		.comparison-toggles {
			flex-direction: column;
		}

		.toggle-btn {
			padding: 0.75rem 1.5rem;
		}

		.comparison-card {
			padding: 2rem 1.5rem;
		}

		.info-bar {
			height: 60px;
		}

		.bar-label {
			font-size: 0.9rem;
		}

		.legend {
			flex-direction: column;
			gap: 1rem;
		}

		.differences-grid {
			grid-template-columns: 1fr;
		}

		.formula-section {
			padding: 2rem 1rem;
		}

		.equation-part {
			font-size: 1rem;
		}
	}
</style>
