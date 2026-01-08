<script lang="ts">
	let selectedPosition = $state<'opening' | 'midgame' | 'endgame'>('opening');

	const positions = {
		opening: {
			title: 'Opening Position',
			moves: 2,
			entropy: 15,
			epiplexity: 85,
			description:
				'Early game has high epiplexity - many patterns and strategies, but relatively low uncertainty about piece positions.',
			icon: '♔'
		},
		midgame: {
			title: 'Midgame',
			moves: 25,
			entropy: 40,
			epiplexity: 60,
			description:
				'Middle game balances tactical complexity (epiplexity) with positional uncertainty (entropy).',
			icon: '♕'
		},
		endgame: {
			title: 'Endgame',
			moves: 50,
			entropy: 25,
			epiplexity: 75,
			description:
				'Endgame has high epiplexity from deep strategic patterns, but fewer pieces means lower entropy.',
			icon: '♖'
		}
	};

	// Simplified chess board representation (8x8)
	const openingBoard = [
		['♜', '♞', '♝', '♛', '♚', '♝', '♞', '♜'],
		['♟', '♟', '♟', '♟', '♟', '♟', '♟', '♟'],
		['·', '·', '·', '·', '·', '·', '·', '·'],
		['·', '·', '·', '·', '·', '·', '·', '·'],
		['·', '·', '·', '·', '·', '·', '·', '·'],
		['·', '·', '·', '·', '·', '·', '·', '·'],
		['♙', '♙', '♙', '♙', '♙', '♙', '♙', '♙'],
		['♖', '♘', '♗', '♕', '♔', '♗', '♘', '♖']
	];

	const midgameBoard = [
		['♜', '·', '·', '·', '♚', '·', '·', '♜'],
		['♟', '·', '♟', '♟', '·', '♟', '♟', '♟'],
		['·', '♟', '♞', '·', '♟', '♞', '·', '·'],
		['·', '·', '♝', '♛', '·', '·', '·', '·'],
		['·', '·', '♗', '♙', '·', '·', '·', '·'],
		['·', '♙', '♘', '·', '♙', '♘', '·', '·'],
		['♙', '·', '♙', '♙', '·', '♙', '♙', '♙'],
		['♖', '·', '·', '♕', '♔', '·', '·', '♖']
	];

	const endgameBoard = [
		['·', '·', '·', '·', '♚', '·', '·', '·'],
		['·', '·', '·', '·', '·', '·', '·', '·'],
		['·', '·', '·', '·', '♟', '·', '·', '·'],
		['·', '·', '·', '·', '·', '·', '·', '·'],
		['·', '·', '·', '♙', '·', '·', '·', '·'],
		['·', '·', '♔', '·', '·', '·', '·', '·'],
		['·', '·', '·', '·', '·', '·', '·', '·'],
		['♖', '·', '·', '·', '·', '·', '·', '·']
	];

	const boards = { opening: openingBoard, midgame: midgameBoard, endgame: endgameBoard };
</script>

<div class="chess-example">
	<div class="explanation">
		<h3>Chess: Strategic Complexity</h3>
		<p>
			Chess demonstrates how <strong>strategic depth</strong> represents epiplexity. The game tree
			contains extractable patterns and strategies that require computational effort to discover.
		</p>

		<div class="insight-box">
			<strong>Epiplexity in Chess:</strong>
			<ul>
				<li>🎯 Opening theory: Memorizable patterns and sequences</li>
				<li>📊 Tactical motifs: Recognizable structures (pins, forks, skewers)</li>
				<li>🧠 Strategic concepts: Long-term patterns requiring deep analysis</li>
				<li>💡 Computer evaluation: Extracting value from position structure</li>
			</ul>
		</div>

		<div class="stage-selector">
			{#each Object.entries(positions) as [key, pos]}
				<button
					class="stage-btn"
					class:active={selectedPosition === key}
					onclick={() => (selectedPosition = key as typeof selectedPosition)}
				>
					<span class="stage-icon">{pos.icon}</span>
					<span>{pos.title}</span>
				</button>
			{/each}
		</div>
	</div>

	<div class="interactive-demo">
		{#each Object.entries(positions) as [key, pos]}
			{#if selectedPosition === key}
				<div class="position-display" key={key}>
					<div class="board-header">
						<h4>{pos.title}</h4>
						<span class="move-count">Move {pos.moves}</span>
					</div>

					<div class="chess-board">
						{#each boards[key] as row, y}
							<div class="board-row">
								{#each row as piece, x}
									<div class="square" class:dark={(x + y) % 2 === 1}>
										<span class="piece">{piece}</span>
									</div>
								{/each}
							</div>
						{/each}
					</div>

					<p class="position-description">{pos.description}</p>

					<div class="metrics">
						<div class="metric-group">
							<h5>Information Breakdown</h5>
							<div class="metric-bars">
								<div class="metric-bar-item">
									<span class="metric-label">Epiplexity (Strategic Depth)</span>
									<div class="metric-bar">
										<div class="bar-fill epiplexity" style="width: {pos.epiplexity}%">
											{pos.epiplexity}%
										</div>
									</div>
								</div>
								<div class="metric-bar-item">
									<span class="metric-label">Entropy (Uncertainty)</span>
									<div class="metric-bar">
										<div class="bar-fill entropy" style="width: {pos.entropy}%">
											{pos.entropy}%
										</div>
									</div>
								</div>
							</div>
						</div>
					</div>
				</div>
			{/if}
		{/each}
	</div>
</div>

<style>
	.chess-example {
		background: rgba(10, 14, 39, 0.6);
		border: 1px solid rgba(102, 126, 234, 0.3);
		border-radius: 16px;
		padding: 2.5rem;
		display: grid;
		grid-template-columns: 1fr 1.5fr;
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
		margin-bottom: 2rem;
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

	.stage-selector {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.stage-btn {
		background: rgba(102, 126, 234, 0.05);
		border: 1px solid rgba(102, 126, 234, 0.2);
		color: #a8b2d1;
		padding: 1rem;
		border-radius: 8px;
		cursor: pointer;
		transition: all 0.3s ease;
		display: flex;
		align-items: center;
		gap: 0.75rem;
		font-size: 1rem;
	}

	.stage-btn:hover {
		background: rgba(102, 126, 234, 0.1);
		border-color: rgba(102, 126, 234, 0.4);
	}

	.stage-btn.active {
		background: rgba(102, 126, 234, 0.15);
		border-color: #667eea;
		color: #e0e6ed;
	}

	.stage-icon {
		font-size: 1.5rem;
	}

	.interactive-demo {
		display: flex;
		flex-direction: column;
	}

	.position-display {
		animation: fadeIn 0.5s ease;
	}

	@keyframes fadeIn {
		from {
			opacity: 0;
			transform: translateY(10px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	.board-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 1.5rem;
	}

	.board-header h4 {
		font-size: 1.5rem;
		color: #667eea;
		margin: 0;
	}

	.move-count {
		background: rgba(102, 126, 234, 0.2);
		color: #667eea;
		padding: 0.5rem 1rem;
		border-radius: 6px;
		font-weight: 600;
	}

	.chess-board {
		background: rgba(0, 0, 0, 0.3);
		border: 2px solid rgba(102, 126, 234, 0.3);
		border-radius: 8px;
		padding: 1rem;
		display: inline-block;
		margin-bottom: 1.5rem;
	}

	.board-row {
		display: flex;
	}

	.square {
		width: 50px;
		height: 50px;
		display: flex;
		align-items: center;
		justify-content: center;
		background: rgba(224, 230, 237, 0.1);
	}

	.square.dark {
		background: rgba(102, 126, 234, 0.15);
	}

	.piece {
		font-size: 2rem;
		user-select: none;
	}

	.position-description {
		color: #a8b2d1;
		line-height: 1.7;
		margin-bottom: 2rem;
		font-size: 1.05rem;
	}

	.metrics {
		background: rgba(0, 0, 0, 0.3);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 8px;
		padding: 1.5rem;
	}

	.metric-group h5 {
		color: #8892b0;
		font-size: 0.9rem;
		text-transform: uppercase;
		letter-spacing: 1px;
		margin: 0 0 1rem 0;
	}

	.metric-bars {
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.metric-bar-item {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.metric-label {
		color: #a8b2d1;
		font-size: 0.9rem;
		font-weight: 600;
	}

	.metric-bar {
		height: 35px;
		background: rgba(0, 0, 0, 0.4);
		border-radius: 6px;
		overflow: hidden;
		border: 1px solid rgba(102, 126, 234, 0.2);
	}

	.bar-fill {
		height: 100%;
		display: flex;
		align-items: center;
		justify-content: center;
		font-weight: 700;
		color: white;
		transition: width 0.5s ease;
		font-size: 0.95rem;
	}

	.bar-fill.epiplexity {
		background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
	}

	.bar-fill.entropy {
		background: linear-gradient(90deg, #f093fb 0%, #f5576c 100%);
	}

	@media (max-width: 1024px) {
		.chess-example {
			grid-template-columns: 1fr;
			gap: 2rem;
			padding: 2rem 1.5rem;
		}

		.square {
			width: 40px;
			height: 40px;
		}

		.piece {
			font-size: 1.5rem;
		}
	}
</style>
