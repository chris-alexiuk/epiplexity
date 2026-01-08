<script lang="ts">
	import { onMount } from 'svelte';

	let selectedRule = $state(30);
	let grid = $state<boolean[][]>([]);
	let isRunning = $state(false);
	let generation = $state(0);
	let speed = $state(100);
	let initialPattern = $state<'single' | 'random' | 'symmetric'>('single');
	let intervalId: number | null = null;

	const rules = [
		{
			number: 15,
			name: 'Rule 15',
			description: 'Simple, predictable - forms basic triangular pattern',
			color: '#4ade80',
			forwardEpi: 20,
			backwardEpi: 20
		},
		{
			number: 30,
			name: 'Rule 30',
			description: 'Chaotic, complex - famous for appearing random',
			color: '#f093fb',
			forwardEpi: 90,
			backwardEpi: 30
		},
		{
			number: 54,
			name: 'Rule 54',
			description: 'Structured chaos - balanced complexity',
			color: '#fbbf24',
			forwardEpi: 60,
			backwardEpi: 70
		},
		{
			number: 110,
			name: 'Rule 110',
			description: 'Turing complete - capable of universal computation',
			color: '#60a5fa',
			forwardEpi: 85,
			backwardEpi: 45
		}
	];

	const WIDTH = 71;
	const HEIGHT = 50;

	// Get the 8 patterns for a rule
	function getRulePatterns(ruleNum: number): boolean[] {
		const patterns = [];
		for (let i = 7; i >= 0; i--) {
			patterns.push(((ruleNum >> i) & 1) === 1);
		}
		return patterns;
	}

	function applyRule(left: boolean, center: boolean, right: boolean, ruleNum: number): boolean {
		const index = (left ? 4 : 0) + (center ? 2 : 0) + (right ? 1 : 0);
		return ((ruleNum >> index) & 1) === 1;
	}

	function initializeGrid() {
		const initialRow = new Array(WIDTH).fill(false);

		if (initialPattern === 'single') {
			initialRow[Math.floor(WIDTH / 2)] = true;
		} else if (initialPattern === 'random') {
			for (let i = 0; i < WIDTH; i++) {
				initialRow[i] = Math.random() > 0.7;
			}
		} else if (initialPattern === 'symmetric') {
			const center = Math.floor(WIDTH / 2);
			initialRow[center] = true;
			initialRow[center - 2] = true;
			initialRow[center + 2] = true;
		}

		grid = [initialRow];
		generation = 0;
	}

	function stepGeneration() {
		if (grid.length >= HEIGHT) {
			stopAutomaton();
			return;
		}

		const currentRow = grid[grid.length - 1];
		const newRow: boolean[] = [];

		for (let i = 0; i < WIDTH; i++) {
			const left = currentRow[i - 1] || false;
			const center = currentRow[i];
			const right = currentRow[i + 1] || false;
			newRow[i] = applyRule(left, center, right, selectedRule);
		}

		grid = [...grid, newRow];
		generation++;
	}

	function runAutomaton() {
		if (isRunning) return;

		if (grid.length === 0) {
			initializeGrid();
		}

		isRunning = true;

		intervalId = setInterval(() => {
			stepGeneration();
		}, speed) as unknown as number;
	}

	function stopAutomaton() {
		if (intervalId !== null) {
			clearInterval(intervalId);
			intervalId = null;
		}
		isRunning = false;
	}

	function resetAutomaton() {
		stopAutomaton();
		grid = [];
		generation = 0;
	}

	function stepOnce() {
		if (grid.length === 0) {
			initializeGrid();
		} else {
			stepGeneration();
		}
	}

	// Update speed when slider changes
	$effect(() => {
		if (isRunning && intervalId !== null) {
			clearInterval(intervalId);
			intervalId = setInterval(() => {
				stepGeneration();
			}, speed) as unknown as number;
		}
	});

	onMount(() => {
		initializeGrid();

		return () => {
			if (intervalId !== null) {
				clearInterval(intervalId);
			}
		};
	});

	const currentRule = $derived(rules.find((r) => r.number === selectedRule));
	const rulePatterns = $derived(getRulePatterns(selectedRule));
</script>

<div class="ca-example">
	<div class="full-width-header">
		<h3>Elementary Cellular Automata: Order-Dependent Epiplexity</h3>
		<p class="subtitle">
			These simple rules create complex patterns. Watch how <strong>reading direction</strong> affects
			the information you can extract - demonstrating that epiplexity depends on the order of observation.
		</p>
	</div>

	<div class="two-column-layout">
		<div class="left-panel">
			<!-- Rule Selection -->
			<div class="control-section">
				<h4>Select Rule</h4>
				<div class="rule-buttons">
					{#each rules as rule}
						<button
							class="rule-button"
							class:active={selectedRule === rule.number}
							onclick={() => {
								selectedRule = rule.number;
								resetAutomaton();
							}}
							style="--rule-color: {rule.color}"
						>
							<span class="rule-num">{rule.number}</span>
							<span class="rule-desc">{rule.description}</span>
						</button>
					{/each}
				</div>
			</div>

			<!-- Rule Visualization -->
			<div class="rule-visualization">
				<h4>Rule {selectedRule} Patterns</h4>
				<div class="patterns-grid">
					{#each [7, 6, 5, 4, 3, 2, 1, 0] as i}
						{@const left = (i & 4) !== 0}
						{@const center = (i & 2) !== 0}
						{@const right = (i & 1) !== 0}
						{@const output = rulePatterns[7 - i]}

						<div class="pattern-item">
							<div class="pattern-input">
								<div class="mini-cell" class:active={left}></div>
								<div class="mini-cell" class:active={center}></div>
								<div class="mini-cell" class:active={right}></div>
							</div>
							<div class="arrow">↓</div>
							<div class="pattern-output">
								<div class="mini-cell" class:active={output} class:highlighted={output}></div>
							</div>
						</div>
					{/each}
				</div>
			</div>

			<!-- Epiplexity Analysis -->
			{#if currentRule}
				<div class="epiplexity-analysis">
					<h4>Epiplexity Analysis</h4>
					<div class="analysis-bars">
						<div class="analysis-item">
							<div class="analysis-header">
								<span>Forward Reading</span>
								<span class="percentage">{currentRule.forwardEpi}%</span>
							</div>
							<div class="analysis-bar">
								<div
									class="bar-fill forward"
									style="width: {currentRule.forwardEpi}%"
								></div>
							</div>
							<p class="analysis-note">Pattern complexity when reading top → bottom</p>
						</div>
						<div class="analysis-item">
							<div class="analysis-header">
								<span>Backward Reading</span>
								<span class="percentage">{currentRule.backwardEpi}%</span>
							</div>
							<div class="analysis-bar">
								<div
									class="bar-fill backward"
									style="width: {currentRule.backwardEpi}%"
								></div>
							</div>
							<p class="analysis-note">Pattern complexity when reading bottom → top</p>
						</div>
					</div>
				</div>
			{/if}
		</div>

		<div class="right-panel">
			<!-- Controls -->
			<div class="playback-controls">
				<div class="control-group">
					<label>
						<span>Initial Pattern</span>
						<select
							bind:value={initialPattern}
							disabled={isRunning}
							onchange={resetAutomaton}
						>
							<option value="single">Single Cell</option>
							<option value="symmetric">Symmetric</option>
							<option value="random">Random</option>
						</select>
					</label>

					<label>
						<span>Speed: {200 - speed}%</span>
						<input
							type="range"
							min="20"
							max="200"
							bind:value={speed}
							class="speed-slider"
						/>
					</label>
				</div>

				<div class="button-group">
					<button onclick={stepOnce} disabled={isRunning} class="step-btn" title="Step Once">
						⏯️ Step
					</button>
					<button
						onclick={isRunning ? stopAutomaton : runAutomaton}
						class="play-btn"
					>
						{isRunning ? '⏸️ Pause' : '▶️ Play'}
					</button>
					<button onclick={resetAutomaton} class="reset-btn"> 🔄 Reset </button>
				</div>
			</div>

			<!-- Canvas -->
			<div class="canvas-container">
				<div class="canvas-header">
					<span class="generation-label">Generation: {generation}/{HEIGHT}</span>
					{#if grid.length >= HEIGHT}
						<span class="complete-badge">Complete!</span>
					{/if}
				</div>

				<div class="ca-grid">
					{#each grid as row, y}
						<div class="ca-row" style="animation-delay: {y * 0.02}s">
							{#each row as cell, x}
								<div
									class="ca-cell"
									class:alive={cell}
									style="--hue: {selectedRule * 2}"
								></div>
							{/each}
						</div>
					{/each}
					{#if grid.length === 0}
						<div class="placeholder">Click "Play" or "Step" to begin evolution</div>
					{/if}
				</div>
			</div>

			<!-- Pattern Stats -->
			{#if grid.length > 0}
				<div class="pattern-stats">
					<div class="stat-item">
						<span class="stat-label">Active Cells</span>
						<span class="stat-value"
							>{grid[grid.length - 1].filter((c) => c).length}/{WIDTH}</span
						>
					</div>
					<div class="stat-item">
						<span class="stat-label">Density</span>
						<span class="stat-value"
							>{((grid[grid.length - 1].filter((c) => c).length / WIDTH) * 100).toFixed(1)}%</span
						>
					</div>
				</div>
			{/if}
		</div>
	</div>
</div>

<style>
	.ca-example {
		background: rgba(10, 14, 39, 0.6);
		border: 1px solid rgba(102, 126, 234, 0.3);
		border-radius: 16px;
		padding: 2.5rem;
	}

	.full-width-header {
		margin-bottom: 2rem;
	}

	.full-width-header h3 {
		font-size: 1.8rem;
		color: #f093fb;
		margin: 0 0 1rem 0;
	}

	.subtitle {
		color: #a8b2d1;
		line-height: 1.7;
		margin: 0;
		font-size: 1.05rem;
	}

	.two-column-layout {
		display: grid;
		grid-template-columns: 400px 1fr;
		gap: 2.5rem;
	}

	.left-panel {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.control-section h4,
	.rule-visualization h4,
	.epiplexity-analysis h4 {
		color: #667eea;
		font-size: 1.1rem;
		margin: 0 0 1rem 0;
	}

	.rule-buttons {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.rule-button {
		background: rgba(102, 126, 234, 0.05);
		border: 2px solid rgba(102, 126, 234, 0.2);
		border-radius: 10px;
		padding: 1rem;
		cursor: pointer;
		transition: all 0.3s ease;
		text-align: left;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.rule-button:hover {
		border-color: var(--rule-color);
		background: rgba(102, 126, 234, 0.1);
		transform: translateX(5px);
	}

	.rule-button.active {
		border-color: var(--rule-color);
		background: rgba(102, 126, 234, 0.15);
		box-shadow: 0 0 20px rgba(102, 126, 234, 0.3);
	}

	.rule-num {
		font-weight: 700;
		color: var(--rule-color);
		font-size: 1.1rem;
	}

	.rule-desc {
		color: #8892b0;
		font-size: 0.9rem;
		line-height: 1.4;
	}

	.rule-visualization {
		background: rgba(0, 0, 0, 0.3);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 10px;
		padding: 1.25rem;
	}

	.patterns-grid {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 0.75rem;
	}

	.pattern-item {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.25rem;
		background: rgba(102, 126, 234, 0.05);
		padding: 0.5rem;
		border-radius: 6px;
	}

	.pattern-input,
	.pattern-output {
		display: flex;
		gap: 2px;
	}

	.mini-cell {
		width: 14px;
		height: 14px;
		background: rgba(102, 126, 234, 0.1);
		border-radius: 2px;
		border: 1px solid rgba(102, 126, 234, 0.2);
	}

	.mini-cell.active {
		background: rgba(102, 126, 234, 0.4);
		border-color: #667eea;
	}

	.mini-cell.highlighted {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		box-shadow: 0 0 8px rgba(102, 126, 234, 0.6);
	}

	.arrow {
		color: #667eea;
		font-size: 0.8rem;
	}

	.epiplexity-analysis {
		background: rgba(0, 0, 0, 0.3);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 10px;
		padding: 1.25rem;
	}

	.analysis-bars {
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
	}

	.analysis-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 0.5rem;
	}

	.analysis-header span {
		color: #a8b2d1;
		font-weight: 600;
		font-size: 0.9rem;
	}

	.percentage {
		color: #667eea !important;
		font-size: 1.1rem !important;
	}

	.analysis-bar {
		height: 32px;
		background: rgba(0, 0, 0, 0.4);
		border-radius: 6px;
		overflow: hidden;
		border: 1px solid rgba(102, 126, 234, 0.2);
	}

	.bar-fill {
		height: 100%;
		transition: width 0.6s ease;
		position: relative;
	}

	.bar-fill.forward {
		background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
	}

	.bar-fill.backward {
		background: linear-gradient(90deg, #f093fb 0%, #f5576c 100%);
	}

	.analysis-note {
		margin: 0.5rem 0 0 0;
		font-size: 0.85rem;
		color: #8892b0;
		font-style: italic;
	}

	.playback-controls {
		background: rgba(0, 0, 0, 0.3);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 10px;
		padding: 1.25rem;
		margin-bottom: 1.5rem;
	}

	.control-group {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 1rem;
		margin-bottom: 1rem;
	}

	label {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	label span {
		color: #8892b0;
		font-weight: 600;
		font-size: 0.85rem;
		text-transform: uppercase;
		letter-spacing: 1px;
	}

	select {
		background: rgba(0, 0, 0, 0.4);
		border: 1px solid rgba(102, 126, 234, 0.3);
		color: #e0e6ed;
		padding: 0.6rem;
		border-radius: 6px;
		font-size: 0.95rem;
		cursor: pointer;
	}

	.speed-slider {
		width: 100%;
		height: 6px;
		background: rgba(0, 0, 0, 0.4);
		border-radius: 3px;
		outline: none;
		-webkit-appearance: none;
	}

	.speed-slider::-webkit-slider-thumb {
		-webkit-appearance: none;
		width: 18px;
		height: 18px;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		border-radius: 50%;
		cursor: pointer;
	}

	.button-group {
		display: grid;
		grid-template-columns: auto 1fr auto;
		gap: 0.75rem;
	}

	button {
		padding: 0.75rem 1.25rem;
		border-radius: 8px;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.3s ease;
		border: none;
		font-size: 0.95rem;
	}

	.step-btn {
		background: rgba(102, 126, 234, 0.1);
		border: 1px solid rgba(102, 126, 234, 0.3);
		color: #a8b2d1;
	}

	.play-btn {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
	}

	.reset-btn {
		background: rgba(245, 87, 108, 0.1);
		border: 1px solid rgba(245, 87, 108, 0.3);
		color: #f5576c;
	}

	button:hover:not(:disabled) {
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
	}

	button:disabled {
		opacity: 0.4;
		cursor: not-allowed;
	}

	.canvas-container {
		background: rgba(0, 0, 0, 0.3);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 10px;
		padding: 1.25rem;
		min-height: 400px;
	}

	.canvas-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 1rem;
	}

	.generation-label {
		color: #8892b0;
		font-weight: 600;
		font-size: 0.9rem;
		text-transform: uppercase;
		letter-spacing: 1px;
	}

	.complete-badge {
		background: linear-gradient(135deg, #4ade80 0%, #22c55e 100%);
		color: white;
		padding: 0.4rem 0.8rem;
		border-radius: 6px;
		font-size: 0.85rem;
		font-weight: 700;
	}

	.ca-grid {
		display: flex;
		flex-direction: column;
		gap: 1px;
		min-height: 350px;
	}

	.ca-row {
		display: flex;
		gap: 1px;
		justify-content: center;
		animation: rowAppear 0.3s ease;
	}

	@keyframes rowAppear {
		from {
			opacity: 0;
			transform: scaleY(0.5);
		}
		to {
			opacity: 1;
			transform: scaleY(1);
		}
	}

	.ca-cell {
		width: 10px;
		height: 10px;
		background: rgba(102, 126, 234, 0.05);
		border-radius: 1px;
		transition: all 0.2s ease;
	}

	.ca-cell.alive {
		background: hsl(var(--hue), 70%, 60%);
		box-shadow: 0 0 4px hsl(var(--hue), 70%, 60%);
	}

	.placeholder {
		text-align: center;
		color: #8892b0;
		padding: 4rem;
		font-style: italic;
		display: flex;
		align-items: center;
		justify-content: center;
		min-height: 350px;
	}

	.pattern-stats {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 1rem;
		margin-top: 1.5rem;
	}

	.stat-item {
		background: rgba(102, 126, 234, 0.05);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 8px;
		padding: 1rem;
		text-align: center;
	}

	.stat-label {
		display: block;
		color: #8892b0;
		font-size: 0.85rem;
		margin-bottom: 0.5rem;
		text-transform: uppercase;
		letter-spacing: 1px;
	}

	.stat-value {
		display: block;
		color: #667eea;
		font-size: 1.4rem;
		font-weight: 700;
	}

	@media (max-width: 1200px) {
		.two-column-layout {
			grid-template-columns: 1fr;
		}

		.patterns-grid {
			grid-template-columns: repeat(8, 1fr);
		}

		.ca-cell {
			width: 8px;
			height: 8px;
		}
	}

	@media (max-width: 768px) {
		.ca-example {
			padding: 1.5rem;
		}

		.patterns-grid {
			grid-template-columns: repeat(4, 1fr);
		}

		.control-group {
			grid-template-columns: 1fr;
		}

		.ca-cell {
			width: 6px;
			height: 6px;
		}
	}
</style>
