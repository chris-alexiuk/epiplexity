<script lang="ts">
	import { onMount } from 'svelte';

	let seed = $state('12345');
	let output = $state<string[]>([]);
	let isGenerating = $state(false);

	// Simple LCG pseudorandom number generator
	function* lcg(seedValue: number) {
		const a = 1664525;
		const c = 1013904223;
		const m = 2 ** 32;
		let current = seedValue;

		while (true) {
			current = (a * current + c) % m;
			yield current;
		}
	}

	function generateNumbers() {
		isGenerating = true;
		output = [];
		const seedNum = parseInt(seed) || 12345;
		const generator = lcg(seedNum);

		let count = 0;
		const interval = setInterval(() => {
			if (count < 20) {
				const value = generator.next().value;
				if (value !== undefined) {
					output = [...output, (value % 100).toString().padStart(2, '0')];
					count++;
				}
			} else {
				clearInterval(interval);
				isGenerating = false;
			}
		}, 100);
	}

	function resetGenerator() {
		output = [];
		isGenerating = false;
	}

	onMount(() => {
		generateNumbers();
	});
</script>

<div class="prng-example">
	<div class="explanation">
		<h3>Cryptographic PRNGs: Pure Epiplexity</h3>
		<p>
			A pseudorandom number generator takes a short <strong>seed</strong> and produces a long
			sequence that appears random to computationally-bounded observers. However, the entire
			sequence is <strong>deterministically generated</strong> from the seed!
		</p>

		<div class="insight-box">
			<strong>Key Insight:</strong> The PRNG output has:
			<ul>
				<li>✅ Near-zero time-bounded entropy (predictable if you know the algorithm and seed)</li>
				<li>✅ High Kolmogorov complexity (long to describe explicitly)</li>
				<li>✅ Therefore: Almost pure epiplexity!</li>
			</ul>
		</div>
	</div>

	<div class="interactive-demo">
		<div class="controls">
			<label>
				<span>Seed:</span>
				<input type="text" bind:value={seed} disabled={isGenerating} />
			</label>

			<div class="buttons">
				<button onclick={generateNumbers} disabled={isGenerating} class="generate-btn">
					{isGenerating ? 'Generating...' : 'Generate'}
				</button>
				<button onclick={resetGenerator} disabled={isGenerating} class="reset-btn"> Reset </button>
			</div>
		</div>

		<div class="output-container">
			<div class="output-label">Generated Numbers:</div>
			<div class="output-grid">
				{#each output as num, i}
					<div class="output-number" style="animation-delay: {i * 0.05}s">{num}</div>
				{/each}
				{#if output.length === 0 && !isGenerating}
					<div class="placeholder">Click "Generate" to see output</div>
				{/if}
			</div>
		</div>

		<div class="metrics">
			<div class="metric">
				<div class="metric-label">Seed Size</div>
				<div class="metric-value">{seed.length} chars</div>
			</div>
			<div class="metric">
				<div class="metric-label">Output Length</div>
				<div class="metric-value">{output.length * 2} chars</div>
			</div>
			<div class="metric epiplexity">
				<div class="metric-label">Epiplexity</div>
				<div class="metric-value">~100%</div>
			</div>
		</div>
	</div>
</div>

<style>
	.prng-example {
		background: rgba(10, 14, 39, 0.6);
		border: 1px solid rgba(102, 126, 234, 0.3);
		border-radius: 16px;
		padding: 2.5rem;
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 3rem;
	}

	.explanation h3 {
		font-size: 1.8rem;
		color: #f093fb;
		margin: 0 0 1.5rem 0;
	}

	.explanation p {
		line-height: 1.7;
		color: #a8b2d1;
		margin-bottom: 1.5rem;
	}

	.insight-box {
		background: rgba(102, 126, 234, 0.1);
		border-left: 4px solid #667eea;
		padding: 1.5rem;
		border-radius: 8px;
		color: #a8b2d1;
		line-height: 1.6;
	}

	.insight-box strong {
		color: #667eea;
		display: block;
		margin-bottom: 0.75rem;
	}

	.insight-box ul {
		margin: 0.75rem 0 0 0;
		padding-left: 1.5rem;
	}

	.insight-box li {
		margin: 0.5rem 0;
	}

	.interactive-demo {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.controls {
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	label {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	label span {
		color: #8892b0;
		font-weight: 600;
		font-size: 0.9rem;
		text-transform: uppercase;
		letter-spacing: 1px;
	}

	input {
		background: rgba(0, 0, 0, 0.3);
		border: 1px solid rgba(102, 126, 234, 0.3);
		color: #e0e6ed;
		padding: 0.75rem 1rem;
		border-radius: 8px;
		font-size: 1rem;
		font-family: 'Courier New', monospace;
	}

	input:focus {
		outline: none;
		border-color: #667eea;
		box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
	}

	.buttons {
		display: flex;
		gap: 1rem;
	}

	button {
		padding: 0.75rem 1.5rem;
		border-radius: 8px;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.3s ease;
		border: none;
		font-size: 1rem;
	}

	.generate-btn {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		flex: 1;
	}

	.generate-btn:hover:not(:disabled) {
		transform: translateY(-2px);
		box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
	}

	.generate-btn:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	.reset-btn {
		background: rgba(102, 126, 234, 0.1);
		border: 1px solid rgba(102, 126, 234, 0.3);
		color: #a8b2d1;
	}

	.reset-btn:hover:not(:disabled) {
		background: rgba(102, 126, 234, 0.2);
	}

	.output-container {
		background: rgba(0, 0, 0, 0.3);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 8px;
		padding: 1.5rem;
	}

	.output-label {
		color: #8892b0;
		font-weight: 600;
		font-size: 0.9rem;
		text-transform: uppercase;
		letter-spacing: 1px;
		margin-bottom: 1rem;
	}

	.output-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(40px, 1fr));
		gap: 0.5rem;
		min-height: 150px;
	}

	.output-number {
		background: linear-gradient(135deg, rgba(102, 126, 234, 0.2) 0%, rgba(118, 75, 162, 0.2) 100%);
		border: 1px solid rgba(102, 126, 234, 0.3);
		padding: 0.75rem;
		border-radius: 6px;
		text-align: center;
		font-family: 'Courier New', monospace;
		font-weight: 600;
		color: #667eea;
		animation: popIn 0.3s ease;
	}

	@keyframes popIn {
		from {
			opacity: 0;
			transform: scale(0.8);
		}
		to {
			opacity: 1;
			transform: scale(1);
		}
	}

	.placeholder {
		grid-column: 1 / -1;
		text-align: center;
		color: #8892b0;
		padding: 3rem;
		font-style: italic;
	}

	.metrics {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1rem;
	}

	.metric {
		background: rgba(102, 126, 234, 0.05);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 8px;
		padding: 1rem;
		text-align: center;
	}

	.metric.epiplexity {
		border-color: #667eea;
		background: rgba(102, 126, 234, 0.15);
	}

	.metric-label {
		color: #8892b0;
		font-size: 0.85rem;
		margin-bottom: 0.5rem;
		text-transform: uppercase;
		letter-spacing: 1px;
	}

	.metric-value {
		color: #e0e6ed;
		font-size: 1.3rem;
		font-weight: 700;
	}

	.metric.epiplexity .metric-value {
		color: #667eea;
	}

	@media (max-width: 1024px) {
		.prng-example {
			grid-template-columns: 1fr;
			gap: 2rem;
			padding: 2rem 1.5rem;
		}

		.output-grid {
			grid-template-columns: repeat(auto-fill, minmax(35px, 1fr));
		}
	}
</style>
