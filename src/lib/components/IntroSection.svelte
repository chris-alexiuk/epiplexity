<script lang="ts">
	import { onMount } from 'svelte';

	let visible = $state(false);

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

		const section = document.getElementById('intro');
		if (section) observer.observe(section);

		return () => observer.disconnect();
	});
</script>

<section class="intro-section" class:visible>
	<div class="container">
		<h2 class="section-title">What is Epiplexity?</h2>

		<div class="content-grid">
			<div class="concept-card">
				<div class="icon">🧩</div>
				<h3>Structural Information</h3>
				<p>
					Epiplexity measures the <strong>structural information</strong> that can be extracted
					from data by computationally-bounded observers. Unlike traditional entropy, it captures
					patterns and structure that require computational effort to discover.
				</p>
			</div>

			<div class="concept-card">
				<div class="icon">🎲</div>
				<h3>Time-Bounded Entropy</h3>
				<p>
					Traditional entropy measures <strong>random, unpredictable</strong> information. It
					represents content that appears random even to observers with bounded computational
					resources and time.
				</p>
			</div>

			<div class="concept-card">
				<div class="icon">⚡</div>
				<h3>Computational Perspective</h3>
				<p>
					The key insight: information should be measured from the perspective of
					<strong>real-world observers</strong> with limited computational power, not idealized
					infinite computation.
				</p>
			</div>
		</div>

		<div class="key-insight">
			<div class="insight-icon">💡</div>
			<div class="insight-content">
				<h4>Key Insight</h4>
				<p>
					"Information = Epiplexity + Time-Bounded Entropy"
				</p>
				<p class="insight-detail">
					This decomposition reveals that what we call "information" consists of two fundamentally
					different types: extractable structure (epiplexity) and irreducible randomness (entropy).
				</p>
			</div>
		</div>

		<div class="definition">
			<h3>Formal Definition</h3>
			<div class="formula">
				<p><strong>Prequential Epiplexity:</strong></p>
				<code>epi<sub>pre</sub>(x) = K(x) - H<sub>T</sub>(x)</code>
			</div>
			<div class="formula">
				<p><strong>Requential Epiplexity:</strong></p>
				<code>epi<sub>req</sub>(x) = epi<sub>pre</sub>(reverse(x))</code>
			</div>
			<p class="formula-explanation">
				Where K(x) is Kolmogorov complexity and H<sub>T</sub>(x) is time-bounded entropy,
				representing the unpredictable information content for computationally bounded observers.
			</p>
		</div>
	</div>
</section>

<style>
	.intro-section {
		padding: 6rem 2rem;
		background: linear-gradient(180deg, rgba(26, 31, 58, 0.5) 0%, rgba(10, 14, 39, 0.8) 100%);
		opacity: 0;
		transform: translateY(50px);
		transition: all 0.8s ease;
	}

	.intro-section.visible {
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
		margin-bottom: 4rem;
		background: linear-gradient(135deg, #667eea 0%, #f093fb 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.content-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
		gap: 2rem;
		margin-bottom: 4rem;
	}

	.concept-card {
		background: rgba(102, 126, 234, 0.05);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 12px;
		padding: 2rem;
		transition: all 0.3s ease;
	}

	.concept-card:hover {
		transform: translateY(-5px);
		border-color: rgba(102, 126, 234, 0.4);
		box-shadow: 0 10px 30px rgba(102, 126, 234, 0.2);
	}

	.icon {
		font-size: 3rem;
		margin-bottom: 1rem;
	}

	.concept-card h3 {
		font-size: 1.5rem;
		margin-bottom: 1rem;
		color: #667eea;
	}

	.concept-card p {
		line-height: 1.7;
		color: #a8b2d1;
	}

	.key-insight {
		background: linear-gradient(135deg, rgba(102, 126, 234, 0.1) 0%, rgba(118, 75, 162, 0.1) 100%);
		border: 2px solid rgba(102, 126, 234, 0.3);
		border-radius: 16px;
		padding: 2.5rem;
		margin: 4rem 0;
		display: flex;
		gap: 2rem;
		align-items: start;
	}

	.insight-icon {
		font-size: 3rem;
		flex-shrink: 0;
	}

	.insight-content h4 {
		font-size: 1.8rem;
		margin: 0 0 1rem 0;
		color: #667eea;
	}

	.insight-content p {
		font-size: 1.3rem;
		margin: 0.5rem 0;
		color: #e0e6ed;
	}

	.insight-detail {
		font-size: 1rem !important;
		color: #a8b2d1 !important;
		line-height: 1.7;
		margin-top: 1rem !important;
	}

	.definition {
		background: rgba(10, 14, 39, 0.6);
		border: 1px solid rgba(102, 126, 234, 0.2);
		border-radius: 12px;
		padding: 2.5rem;
		margin-top: 3rem;
	}

	.definition h3 {
		font-size: 1.8rem;
		margin-bottom: 2rem;
		color: #f093fb;
		text-align: center;
	}

	.formula {
		background: rgba(0, 0, 0, 0.3);
		border-left: 4px solid #667eea;
		padding: 1.5rem;
		margin: 1.5rem 0;
		border-radius: 4px;
	}

	.formula p {
		margin: 0 0 0.5rem 0;
		color: #667eea;
		font-weight: 600;
	}

	.formula code {
		font-size: 1.2rem;
		color: #f093fb;
		font-family: 'Courier New', monospace;
		display: block;
		margin-top: 0.5rem;
	}

	.formula-explanation {
		margin-top: 2rem;
		color: #8892b0;
		line-height: 1.7;
		font-size: 0.95rem;
	}

	@media (max-width: 768px) {
		.intro-section {
			padding: 4rem 1rem;
		}

		.content-grid {
			grid-template-columns: 1fr;
			gap: 1.5rem;
		}

		.key-insight {
			flex-direction: column;
			padding: 2rem;
		}

		.definition {
			padding: 1.5rem;
		}
	}
</style>
