<script lang="ts">
	import { onMount } from 'svelte';

	let visible = $state(false);
	let activeParadox = $state(0);

	const paradoxes = [
		{
			number: 1,
			title: 'Information Cannot Be Increased by Deterministic Transformations',
			problem:
				'Traditional information theory claims deterministic functions cannot increase information.',
			reality:
				'But computation can create structure! A pseudorandom number generator takes a short seed and produces long, structured sequences.',
			example: 'CSPRNG',
			icon: '🔐'
		},
		{
			number: 2,
			title: 'Information is Independent of Factorization Order',
			problem:
				'Traditional theory says the order of encoding data dimensions should not matter for total information.',
			reality:
				'But cellular automata show that reading backward vs. forward reveals different patterns. The order matters for extractable structure!',
			example: 'Elementary Cellular Automata',
			icon: '🔄'
		},
		{
			number: 3,
			title: 'Likelihood Modeling is Merely Distribution Matching',
			problem:
				'The view that generative models just match probability distributions misses something crucial.',
			reality:
				'Models that generate data also learn to extract and represent structural patterns, not just match statistics.',
			example: 'Large Language Models',
			icon: '🤖'
		}
	];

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

		const section = document.getElementById('paradoxes');
		if (section) observer.observe(section);

		return () => observer.disconnect();
	});
</script>

<section class="paradoxes-section" class:visible>
	<div class="container">
		<h2 class="section-title">The Three Paradoxes</h2>
		<p class="section-subtitle">
			Traditional information theory faces fundamental challenges when applied to computational
			intelligence
		</p>

		<div class="paradoxes-container">
			<div class="paradox-selector">
				{#each paradoxes as paradox, i}
					<button
						class="paradox-tab"
						class:active={activeParadox === i}
						onclick={() => (activeParadox = i)}
					>
						<span class="tab-number">{paradox.number}</span>
						<span class="tab-icon">{paradox.icon}</span>
					</button>
				{/each}
			</div>

			<div class="paradox-content">
				{#each paradoxes as paradox, i}
					{#if activeParadox === i}
						<div class="paradox-card" key={i}>
							<div class="paradox-header">
								<span class="paradox-icon">{paradox.icon}</span>
								<h3>{paradox.title}</h3>
							</div>

							<div class="paradox-body">
								<div class="problem-section">
									<h4>📚 Traditional View</h4>
									<p>{paradox.problem}</p>
								</div>

								<div class="arrow">↓</div>

								<div class="reality-section">
									<h4>💡 The Reality</h4>
									<p>{paradox.reality}</p>
								</div>

								<div class="example-tag">
									<span>Example:</span> {paradox.example}
								</div>
							</div>
						</div>
					{/if}
				{/each}
			</div>
		</div>

		<div class="resolution">
			<h3>The Resolution</h3>
			<p>
				Epiplexity resolves these paradoxes by recognizing that <strong
					>structural information is distinct from random information</strong
				>. Deterministic transformations can create epiplexity (structure) while preserving entropy
				(randomness). The order of observation matters because it affects which patterns are
				computationally accessible. And generative models succeed by learning to extract and
				represent epiplexity, not just entropy.
			</p>
		</div>
	</div>
</section>

<style>
	.paradoxes-section {
		padding: 6rem 2rem;
		background: linear-gradient(180deg, rgba(10, 14, 39, 0.8) 0%, rgba(26, 31, 58, 0.5) 100%);
		opacity: 0;
		transform: translateY(50px);
		transition: all 0.8s ease;
	}

	.paradoxes-section.visible {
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
		background: linear-gradient(135deg, #f093fb 0%, #667eea 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.section-subtitle {
		text-align: center;
		color: #8892b0;
		font-size: 1.1rem;
		margin-bottom: 4rem;
		max-width: 700px;
		margin-left: auto;
		margin-right: auto;
	}

	.paradoxes-container {
		margin-bottom: 4rem;
	}

	.paradox-selector {
		display: flex;
		justify-content: center;
		gap: 2rem;
		margin-bottom: 3rem;
	}

	.paradox-tab {
		background: rgba(102, 126, 234, 0.1);
		border: 2px solid rgba(102, 126, 234, 0.3);
		border-radius: 12px;
		padding: 1.5rem;
		cursor: pointer;
		transition: all 0.3s ease;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.5rem;
		min-width: 100px;
	}

	.paradox-tab:hover {
		transform: translateY(-5px);
		border-color: rgba(102, 126, 234, 0.5);
		background: rgba(102, 126, 234, 0.15);
	}

	.paradox-tab.active {
		background: linear-gradient(135deg, rgba(102, 126, 234, 0.2) 0%, rgba(118, 75, 162, 0.2) 100%);
		border-color: #667eea;
		transform: translateY(-5px);
		box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
	}

	.tab-number {
		font-size: 1.5rem;
		font-weight: 700;
		color: #667eea;
	}

	.tab-icon {
		font-size: 2rem;
	}

	.paradox-content {
		min-height: 500px;
	}

	.paradox-card {
		background: rgba(10, 14, 39, 0.6);
		border: 1px solid rgba(102, 126, 234, 0.3);
		border-radius: 16px;
		padding: 2.5rem;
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

	.paradox-header {
		display: flex;
		align-items: center;
		gap: 1.5rem;
		margin-bottom: 2rem;
		padding-bottom: 1.5rem;
		border-bottom: 2px solid rgba(102, 126, 234, 0.2);
	}

	.paradox-icon {
		font-size: 3rem;
	}

	.paradox-header h3 {
		font-size: 1.8rem;
		color: #f093fb;
		margin: 0;
		line-height: 1.3;
	}

	.paradox-body {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.problem-section,
	.reality-section {
		background: rgba(0, 0, 0, 0.3);
		padding: 2rem;
		border-radius: 12px;
		border-left: 4px solid;
	}

	.problem-section {
		border-left-color: #f093fb;
	}

	.reality-section {
		border-left-color: #667eea;
	}

	.problem-section h4,
	.reality-section h4 {
		margin: 0 0 1rem 0;
		font-size: 1.2rem;
		color: #e0e6ed;
	}

	.problem-section p,
	.reality-section p {
		margin: 0;
		line-height: 1.7;
		color: #a8b2d1;
		font-size: 1.05rem;
	}

	.arrow {
		text-align: center;
		font-size: 2rem;
		color: #667eea;
		animation: bounce 2s ease-in-out infinite;
	}

	@keyframes bounce {
		0%,
		100% {
			transform: translateY(0);
		}
		50% {
			transform: translateY(10px);
		}
	}

	.example-tag {
		background: linear-gradient(135deg, rgba(102, 126, 234, 0.2) 0%, rgba(118, 75, 162, 0.2) 100%);
		padding: 1rem 1.5rem;
		border-radius: 8px;
		border: 1px solid rgba(102, 126, 234, 0.3);
		text-align: center;
		font-size: 1.1rem;
		color: #e0e6ed;
	}

	.example-tag span {
		color: #667eea;
		font-weight: 600;
	}

	.resolution {
		background: linear-gradient(135deg, rgba(102, 126, 234, 0.15) 0%, rgba(118, 75, 162, 0.15) 100%);
		border: 2px solid rgba(102, 126, 234, 0.3);
		border-radius: 16px;
		padding: 2.5rem;
		margin-top: 4rem;
	}

	.resolution h3 {
		font-size: 2rem;
		color: #667eea;
		margin: 0 0 1.5rem 0;
		text-align: center;
	}

	.resolution p {
		font-size: 1.1rem;
		line-height: 1.8;
		color: #a8b2d1;
		margin: 0;
	}

	@media (max-width: 768px) {
		.paradoxes-section {
			padding: 4rem 1rem;
		}

		.paradox-selector {
			gap: 1rem;
		}

		.paradox-tab {
			padding: 1rem;
			min-width: 80px;
		}

		.tab-number {
			font-size: 1.2rem;
		}

		.tab-icon {
			font-size: 1.5rem;
		}

		.paradox-card {
			padding: 1.5rem;
		}

		.paradox-header {
			flex-direction: column;
			text-align: center;
		}

		.paradox-header h3 {
			font-size: 1.4rem;
		}

		.resolution {
			padding: 1.5rem;
		}
	}
</style>
