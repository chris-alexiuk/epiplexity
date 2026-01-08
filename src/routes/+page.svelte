<script lang="ts">
	import Hero from '$lib/components/Hero.svelte';
	import Navigation from '$lib/components/Navigation.svelte';
	import IntroSection from '$lib/components/IntroSection.svelte';
	import ParadoxesSection from '$lib/components/ParadoxesSection.svelte';
	import ComparisonSection from '$lib/components/ComparisonSection.svelte';
	import ExamplesSection from '$lib/components/ExamplesSection.svelte';
	import QuizSection from '$lib/components/QuizSection.svelte';

	let currentSection = $state('intro');
</script>

<svelte:head>
	<title>From Entropy to Epiplexity | Interactive Learning Experience</title>
	<meta name="description" content="Learn about epiplexity, structural information, and the three paradoxes that challenge traditional information theory through interactive visualizations." />
</svelte:head>

<div class="app-container">
	<Navigation bind:currentSection />

	<main>
		<Hero />

		<div id="intro">
			<IntroSection />
		</div>

		<div id="paradoxes">
			<ParadoxesSection />
		</div>

		<div id="comparison">
			<ComparisonSection />
		</div>

		<div id="examples">
			<ExamplesSection />
		</div>

		<div id="quiz">
			<QuizSection />
		</div>
	</main>
</div>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
		background: linear-gradient(135deg, #0a0e27 0%, #1a1f3a 100%);
		color: #e0e6ed;
		overflow-x: hidden;
	}

	:global(*) {
		box-sizing: border-box;
	}

	.app-container {
		min-height: 100vh;
	}

	main {
		position: relative;
		z-index: 1;
	}

	main > div {
		scroll-margin-top: 80px;
	}
</style>
