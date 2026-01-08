<script lang="ts">
	import { onMount } from 'svelte';
	import PRNGExample from './examples/PRNGExample.svelte';
	import CellularAutomataExample from './examples/CellularAutomataExample.svelte';
	import ChessExample from './examples/ChessExample.svelte';

	let visible = $state(false);
	let activeExample = $state<'prng' | 'ca' | 'chess'>('prng');

	const examples = [
		{ id: 'prng' as const, title: 'CSPRNG', icon: '🔐', description: 'Pseudorandom Number Generators' },
		{
			id: 'ca' as const,
			title: 'Cellular Automata',
			icon: '🔄',
			description: 'Elementary CA Rules'
		},
		{ id: 'chess' as const, title: 'Chess', icon: '♟️', description: 'Strategic Complexity' }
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

		const section = document.getElementById('examples');
		if (section) observer.observe(section);

		return () => observer.disconnect();
	});
</script>

<section class="examples-section" class:visible>
	<div class="container">
		<h2 class="section-title">Interactive Examples</h2>
		<p class="section-subtitle">
			Explore how epiplexity manifests in real computational systems
		</p>

		<div class="example-tabs">
			{#each examples as example}
				<button
					class="example-tab"
					class:active={activeExample === example.id}
					onclick={() => (activeExample = example.id)}
				>
					<span class="tab-icon">{example.icon}</span>
					<div class="tab-content">
						<h4>{example.title}</h4>
						<p>{example.description}</p>
					</div>
				</button>
			{/each}
		</div>

		<div class="example-content">
			{#if activeExample === 'prng'}
				<PRNGExample />
			{:else if activeExample === 'ca'}
				<CellularAutomataExample />
			{:else if activeExample === 'chess'}
				<ChessExample />
			{/if}
		</div>
	</div>
</section>

<style>
	.examples-section {
		padding: 6rem 2rem;
		background: linear-gradient(180deg, rgba(10, 14, 39, 0.8) 0%, rgba(26, 31, 58, 0.5) 100%);
		opacity: 0;
		transform: translateY(50px);
		transition: all 0.8s ease;
		min-height: 100vh;
	}

	.examples-section.visible {
		opacity: 1;
		transform: translateY(0);
	}

	.container {
		max-width: 1400px;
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
	}

	.example-tabs {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
		gap: 1.5rem;
		margin-bottom: 3rem;
	}

	.example-tab {
		background: rgba(102, 126, 234, 0.05);
		border: 2px solid rgba(102, 126, 234, 0.2);
		border-radius: 12px;
		padding: 1.5rem;
		cursor: pointer;
		transition: all 0.3s ease;
		display: flex;
		align-items: center;
		gap: 1rem;
		text-align: left;
	}

	.example-tab:hover {
		transform: translateY(-5px);
		border-color: rgba(102, 126, 234, 0.4);
		background: rgba(102, 126, 234, 0.1);
	}

	.example-tab.active {
		background: linear-gradient(135deg, rgba(102, 126, 234, 0.2) 0%, rgba(118, 75, 162, 0.2) 100%);
		border-color: #667eea;
		box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
	}

	.tab-icon {
		font-size: 2.5rem;
		flex-shrink: 0;
	}

	.tab-content h4 {
		margin: 0 0 0.25rem 0;
		font-size: 1.3rem;
		color: #e0e6ed;
	}

	.tab-content p {
		margin: 0;
		font-size: 0.95rem;
		color: #8892b0;
	}

	.example-content {
		min-height: 500px;
		animation: fadeIn 0.5s ease;
	}

	@keyframes fadeIn {
		from {
			opacity: 0;
		}
		to {
			opacity: 1;
		}
	}

	@media (max-width: 768px) {
		.examples-section {
			padding: 4rem 1rem;
		}

		.example-tabs {
			grid-template-columns: 1fr;
			gap: 1rem;
		}

		.example-tab {
			padding: 1rem;
		}

		.tab-icon {
			font-size: 2rem;
		}
	}
</style>
