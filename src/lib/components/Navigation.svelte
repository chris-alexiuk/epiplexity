<script lang="ts">
	let { currentSection = $bindable() } = $props();
	let isScrolled = $state(false);

	if (typeof window !== 'undefined') {
		window.addEventListener('scroll', () => {
			isScrolled = window.scrollY > 50;
		});
	}

	const sections = [
		{ id: 'intro', label: 'Introduction' },
		{ id: 'paradoxes', label: 'Three Paradoxes' },
		{ id: 'comparison', label: 'Epiplexity vs Entropy' },
		{ id: 'examples', label: 'Examples' },
		{ id: 'quiz', label: 'Quiz' }
	];

	function scrollToSection(sectionId: string) {
		const element = document.getElementById(sectionId);
		if (element) {
			element.scrollIntoView({ behavior: 'smooth' });
			currentSection = sectionId;
		}
	}
</script>

<nav class:scrolled={isScrolled}>
	<div class="nav-container">
		<div class="logo">
			<span class="gradient-text">Epiplexity</span>
		</div>

		<ul class="nav-links">
			{#each sections as section}
				<li>
					<button
						class="nav-link"
						class:active={currentSection === section.id}
						onclick={() => scrollToSection(section.id)}
					>
						{section.label}
					</button>
				</li>
			{/each}
		</ul>
	</div>
</nav>

<style>
	nav {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		z-index: 1000;
		background: rgba(10, 14, 39, 0.7);
		backdrop-filter: blur(10px);
		transition: all 0.3s ease;
		border-bottom: 1px solid rgba(255, 255, 255, 0.1);
	}

	nav.scrolled {
		background: rgba(10, 14, 39, 0.95);
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
	}

	.nav-container {
		max-width: 1400px;
		margin: 0 auto;
		padding: 1rem 2rem;
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.logo {
		font-size: 1.5rem;
		font-weight: 700;
		letter-spacing: -0.5px;
	}

	.gradient-text {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.nav-links {
		display: flex;
		gap: 2rem;
		list-style: none;
		margin: 0;
		padding: 0;
	}

	.nav-link {
		background: none;
		border: none;
		color: #a8b2d1;
		font-size: 0.95rem;
		cursor: pointer;
		padding: 0.5rem 1rem;
		border-radius: 6px;
		transition: all 0.3s ease;
		position: relative;
		font-weight: 500;
	}

	.nav-link:hover {
		color: #e0e6ed;
		background: rgba(102, 126, 234, 0.1);
	}

	.nav-link.active {
		color: #667eea;
		background: rgba(102, 126, 234, 0.15);
	}

	.nav-link.active::after {
		content: '';
		position: absolute;
		bottom: 0;
		left: 50%;
		transform: translateX(-50%);
		width: 40px;
		height: 2px;
		background: linear-gradient(90deg, #667eea, #764ba2);
		border-radius: 2px;
	}

	@media (max-width: 768px) {
		.nav-container {
			padding: 1rem;
		}

		.nav-links {
			gap: 0.5rem;
		}

		.nav-link {
			padding: 0.4rem 0.6rem;
			font-size: 0.85rem;
		}

		.logo {
			font-size: 1.2rem;
		}
	}
</style>
