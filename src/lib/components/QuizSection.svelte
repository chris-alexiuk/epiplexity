<script lang="ts">
	import { onMount } from 'svelte';

	let visible = $state(false);
	let currentQuiz = $state(0);
	let selectedAnswers = $state<(number | null)[]>([null, null, null, null]);
	let showResults = $state(false);

	const quizzes = [
		{
			question: 'What is epiplexity?',
			options: [
				'Random, unpredictable information',
				'Structural information extractable by computationally-bounded observers',
				'The total amount of information in a system',
				'A measure of computational complexity'
			],
			correctAnswer: 1,
			explanation:
				'Epiplexity specifically measures structural information that can be extracted by computationally-bounded observers, distinguishing it from random entropy.'
		},
		{
			question: 'What does a CSPRNG demonstrate about information?',
			options: [
				'Deterministic transformations cannot create any information',
				'Deterministic transformations can create epiplexity (structural information)',
				'All information is random',
				'Entropy and epiplexity are the same thing'
			],
			correctAnswer: 1,
			explanation:
				'A CSPRNG shows that deterministic computation can create epiplexity - it transforms a short seed into a long sequence with extractable structure, even though it appears random to bounded observers.'
		},
		{
			question: 'Why does order matter for epiplexity in cellular automata?',
			options: [
				'Order does not matter for information',
				'Reading forward vs backward reveals different extractable patterns',
				'Cellular automata are always random',
				'The entropy changes with reading direction'
			],
			correctAnswer: 1,
			explanation:
				'Epiplexity is order-dependent because the patterns you can extract depend on the direction of observation. This is different from traditional entropy, which is order-independent.'
		},
		{
			question: 'What is the relationship between total information, epiplexity, and entropy?',
			options: [
				'Information = Epiplexity × Entropy',
				'Information = Epiplexity + Time-Bounded Entropy',
				'Information = Epiplexity - Entropy',
				'They are all the same thing'
			],
			correctAnswer: 1,
			explanation:
				'The fundamental equation is: Information = Epiplexity + Time-Bounded Entropy. This decomposes total information into extractable structure (epiplexity) and irreducible randomness (entropy).'
		}
	];

	function selectAnswer(quizIndex: number, answerIndex: number) {
		selectedAnswers[quizIndex] = answerIndex;
	}

	function submitQuiz() {
		showResults = true;
	}

	function resetQuiz() {
		selectedAnswers = [null, null, null, null];
		showResults = false;
		currentQuiz = 0;
	}

	function getScore() {
		return selectedAnswers.filter((answer, index) => answer === quizzes[index].correctAnswer)
			.length;
	}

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

		const section = document.getElementById('quiz');
		if (section) observer.observe(section);

		return () => observer.disconnect();
	});
</script>

<section class="quiz-section" class:visible id="quiz">
	<div class="container">
		<h2 class="section-title">Test Your Understanding</h2>
		<p class="section-subtitle">
			Challenge yourself with these questions about epiplexity and information theory
		</p>

		<div class="quiz-container">
			{#if !showResults}
				{#each quizzes as quiz, quizIndex}
					<div class="quiz-card" class:active={currentQuiz === quizIndex}>
						<div class="quiz-header">
							<span class="quiz-number">Question {quizIndex + 1}</span>
							<h3>{quiz.question}</h3>
						</div>

						<div class="options">
							{#each quiz.options as option, optionIndex}
								<button
									class="option"
									class:selected={selectedAnswers[quizIndex] === optionIndex}
									onclick={() => selectAnswer(quizIndex, optionIndex)}
								>
									<span class="option-letter">{String.fromCharCode(65 + optionIndex)}</span>
									<span class="option-text">{option}</span>
								</button>
							{/each}
						</div>
					</div>
				{/each}

				<div class="quiz-controls">
					<div class="progress">
						{selectedAnswers.filter((a) => a !== null).length} / {quizzes.length} answered
					</div>
					<button
						class="submit-btn"
						onclick={submitQuiz}
						disabled={selectedAnswers.some((a) => a === null)}
					>
						Submit Quiz
					</button>
				</div>
			{:else}
				<div class="results-container">
					<div class="results-header">
						<h3>Quiz Results</h3>
						<div class="score">
							<span class="score-number">{getScore()}</span>
							<span class="score-total">/ {quizzes.length}</span>
						</div>
					</div>

					<div class="results-grid">
						{#each quizzes as quiz, index}
							{@const isCorrect = selectedAnswers[index] === quiz.correctAnswer}
							<div class="result-card" class:correct={isCorrect} class:incorrect={!isCorrect}>
								<div class="result-header">
									<span class="result-icon">{isCorrect ? '✓' : '✗'}</span>
									<h4>Question {index + 1}</h4>
								</div>

								<p class="question-text">{quiz.question}</p>

								<div class="answer-info">
									<div class="your-answer">
										<strong>Your answer:</strong>
										{quiz.options[selectedAnswers[index] ?? 0]}
									</div>
									{#if !isCorrect}
										<div class="correct-answer">
											<strong>Correct answer:</strong>
											{quiz.options[quiz.correctAnswer]}
										</div>
									{/if}
								</div>

								<div class="explanation">
									<strong>Explanation:</strong>
									{quiz.explanation}
								</div>
							</div>
						{/each}
					</div>

					<button class="retry-btn" onclick={resetQuiz}>Try Again</button>
				</div>
			{/if}
		</div>
	</div>
</section>

<style>
	.quiz-section {
		padding: 6rem 2rem;
		background: linear-gradient(180deg, rgba(26, 31, 58, 0.5) 0%, rgba(10, 14, 39, 0.9) 100%);
		opacity: 0;
		transform: translateY(50px);
		transition: all 0.8s ease;
		min-height: 100vh;
	}

	.quiz-section.visible {
		opacity: 1;
		transform: translateY(0);
	}

	.container {
		max-width: 900px;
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
		margin-bottom: 4rem;
	}

	.quiz-container {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.quiz-card {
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

	.quiz-header {
		margin-bottom: 2rem;
	}

	.quiz-number {
		display: inline-block;
		background: rgba(102, 126, 234, 0.2);
		color: #667eea;
		padding: 0.5rem 1rem;
		border-radius: 6px;
		font-weight: 600;
		font-size: 0.9rem;
		margin-bottom: 1rem;
	}

	.quiz-header h3 {
		font-size: 1.5rem;
		color: #e0e6ed;
		margin: 1rem 0 0 0;
		line-height: 1.4;
	}

	.options {
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.option {
		background: rgba(102, 126, 234, 0.05);
		border: 2px solid rgba(102, 126, 234, 0.2);
		border-radius: 12px;
		padding: 1.25rem;
		display: flex;
		align-items: center;
		gap: 1rem;
		cursor: pointer;
		transition: all 0.3s ease;
		text-align: left;
	}

	.option:hover {
		background: rgba(102, 126, 234, 0.1);
		border-color: rgba(102, 126, 234, 0.4);
		transform: translateX(5px);
	}

	.option.selected {
		background: rgba(102, 126, 234, 0.2);
		border-color: #667eea;
		box-shadow: 0 5px 20px rgba(102, 126, 234, 0.3);
	}

	.option-letter {
		width: 35px;
		height: 35px;
		background: rgba(102, 126, 234, 0.2);
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		font-weight: 700;
		color: #667eea;
		flex-shrink: 0;
	}

	.option.selected .option-letter {
		background: #667eea;
		color: white;
	}

	.option-text {
		color: #a8b2d1;
		font-size: 1.05rem;
		line-height: 1.5;
	}

	.option.selected .option-text {
		color: #e0e6ed;
	}

	.quiz-controls {
		display: flex;
		justify-content: space-between;
		align-items: center;
		background: rgba(10, 14, 39, 0.6);
		border: 1px solid rgba(102, 126, 234, 0.3);
		border-radius: 12px;
		padding: 1.5rem 2rem;
	}

	.progress {
		color: #a8b2d1;
		font-weight: 600;
	}

	.submit-btn,
	.retry-btn {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border: none;
		padding: 1rem 2.5rem;
		border-radius: 8px;
		font-weight: 600;
		font-size: 1.05rem;
		cursor: pointer;
		transition: all 0.3s ease;
	}

	.submit-btn:hover:not(:disabled),
	.retry-btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
	}

	.submit-btn:disabled {
		opacity: 0.4;
		cursor: not-allowed;
	}

	.results-container {
		animation: fadeIn 0.5s ease;
	}

	.results-header {
		background: rgba(10, 14, 39, 0.6);
		border: 1px solid rgba(102, 126, 234, 0.3);
		border-radius: 16px;
		padding: 2.5rem;
		text-align: center;
		margin-bottom: 2rem;
	}

	.results-header h3 {
		font-size: 2rem;
		color: #f093fb;
		margin: 0 0 1.5rem 0;
	}

	.score {
		display: flex;
		align-items: baseline;
		justify-content: center;
		gap: 0.5rem;
	}

	.score-number {
		font-size: 4rem;
		font-weight: 700;
		background: linear-gradient(135deg, #667eea 0%, #f093fb 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.score-total {
		font-size: 2rem;
		color: #8892b0;
	}

	.results-grid {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
		margin-bottom: 2rem;
	}

	.result-card {
		background: rgba(10, 14, 39, 0.6);
		border: 2px solid;
		border-radius: 12px;
		padding: 2rem;
	}

	.result-card.correct {
		border-color: rgba(46, 213, 115, 0.5);
		background: rgba(46, 213, 115, 0.05);
	}

	.result-card.incorrect {
		border-color: rgba(245, 87, 108, 0.5);
		background: rgba(245, 87, 108, 0.05);
	}

	.result-header {
		display: flex;
		align-items: center;
		gap: 1rem;
		margin-bottom: 1rem;
	}

	.result-icon {
		width: 40px;
		height: 40px;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		font-weight: 700;
		font-size: 1.2rem;
	}

	.result-card.correct .result-icon {
		background: rgba(46, 213, 115, 0.2);
		color: #2ed573;
	}

	.result-card.incorrect .result-icon {
		background: rgba(245, 87, 108, 0.2);
		color: #f5576c;
	}

	.result-header h4 {
		color: #e0e6ed;
		margin: 0;
		font-size: 1.2rem;
	}

	.question-text {
		color: #a8b2d1;
		margin-bottom: 1.5rem;
		font-size: 1.05rem;
	}

	.answer-info {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
		margin-bottom: 1.5rem;
	}

	.your-answer,
	.correct-answer {
		padding: 1rem;
		border-radius: 8px;
		background: rgba(0, 0, 0, 0.3);
	}

	.your-answer strong,
	.correct-answer strong {
		display: block;
		margin-bottom: 0.5rem;
		color: #8892b0;
		font-size: 0.9rem;
	}

	.your-answer {
		color: #a8b2d1;
	}

	.correct-answer {
		border-left: 4px solid #2ed573;
		color: #2ed573;
	}

	.explanation {
		background: rgba(102, 126, 234, 0.1);
		border-left: 4px solid #667eea;
		padding: 1.25rem;
		border-radius: 8px;
		color: #a8b2d1;
		line-height: 1.6;
	}

	.explanation strong {
		color: #667eea;
		display: block;
		margin-bottom: 0.5rem;
	}

	.retry-btn {
		width: 100%;
	}

	@media (max-width: 768px) {
		.quiz-section {
			padding: 4rem 1rem;
		}

		.quiz-card {
			padding: 1.5rem;
		}

		.option {
			padding: 1rem;
		}

		.quiz-controls {
			flex-direction: column;
			gap: 1rem;
			padding: 1.5rem;
		}

		.submit-btn,
		.retry-btn {
			width: 100%;
		}

		.score-number {
			font-size: 3rem;
		}
	}
</style>
