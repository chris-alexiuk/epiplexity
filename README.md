# From Entropy to Epiplexity

An interactive educational website that teaches the concepts from the paper "From Entropy to Epiplexity: Rethinking Information for Computationally Bounded Intelligence" through beautiful visualizations, animations, and quizzes.

## Overview

This website breaks down complex information theory concepts into digestible, interactive sections:

- **Introduction**: Learn what epiplexity is and how it differs from traditional entropy
- **Three Paradoxes**: Explore the fundamental challenges to traditional information theory
- **Epiplexity vs Entropy**: Visualize the difference between structural and random information
- **Interactive Examples**: Experience epiplexity through PRNG, cellular automata, and chess demonstrations
- **Quiz**: Test your understanding with interactive questions

## Features

- 🎨 Beautiful gradient-based UI with smooth animations
- 🖱️ Interactive visualizations and examples
- 📱 Fully responsive design
- ⚡ Fast performance with Svelte 5 and Bun
- 🎯 Educational quizzes with explanations
- 🌊 Smooth scrolling navigation

## Tech Stack

- **Framework**: Svelte 5 (with SvelteKit)
- **Runtime**: Bun
- **Styling**: Component-scoped CSS with gradients and animations
- **TypeScript**: Full type safety

## Getting Started

### Prerequisites

- [Bun](https://bun.sh/) installed on your system

### Installation

1. Install dependencies:
```bash
bun install
```

2. Start the development server:
```bash
bun run dev
```

3. Open your browser to [http://localhost:5173](http://localhost:5173)

### Building for Production

```bash
bun run build
```

Preview the production build:
```bash
bun run preview
```

## Project Structure

```
src/
├── routes/
│   ├── +page.svelte          # Main page
│   ├── +layout.svelte         # Layout wrapper
│   └── app.html               # HTML template
├── lib/
│   └── components/
│       ├── Hero.svelte                    # Landing section
│       ├── Navigation.svelte              # Sticky navigation
│       ├── IntroSection.svelte            # Introduction to epiplexity
│       ├── ParadoxesSection.svelte        # Three paradoxes explained
│       ├── ComparisonSection.svelte       # Epiplexity vs Entropy
│       ├── ExamplesSection.svelte         # Interactive examples container
│       ├── QuizSection.svelte             # Quiz with results
│       └── examples/
│           ├── PRNGExample.svelte         # PRNG demonstration
│           ├── CellularAutomataExample.svelte  # CA Rules 15, 30, 54
│           └── ChessExample.svelte        # Chess position analysis
```

## Key Concepts Covered

### Epiplexity
Structural information that can be extracted by computationally-bounded observers. Unlike traditional entropy, epiplexity captures patterns and structure that require computational effort to discover.

### Time-Bounded Entropy
Random, unpredictable information that appears random even to observers with bounded computational resources.

### The Fundamental Equation
```
Information = Epiplexity + Time-Bounded Entropy
```

### The Three Paradoxes

1. **Information Cannot Be Increased by Deterministic Transformations**
   - Traditional view vs. reality of CSPRNGs creating structure

2. **Information is Independent of Factorization Order**
   - How cellular automata show order-dependence of extractable patterns

3. **Likelihood Modeling is Merely Distribution Matching**
   - The deeper role of generative models in learning structure

## Interactive Features

### PRNG Example
- Generate pseudorandom numbers from a seed
- Visualize how ~100% epiplexity content is created deterministically
- Live metrics showing the transformation

### Cellular Automata
- Run Elementary CA Rules (15, 30, 54)
- Compare forward and backward epiplexity
- See how reading order affects extractable patterns

### Chess Positions
- Explore opening, midgame, and endgame positions
- Visualize the balance of epiplexity and entropy
- Understand strategic depth as structural information

### Quiz System
- 4 comprehensive questions
- Immediate feedback with explanations
- Score tracking and retry functionality

## Design Philosophy

The website uses a dark gradient theme with purple/blue accents to create a modern, tech-forward aesthetic that matches the cutting-edge nature of the research. Animations are used purposefully to illustrate concepts rather than just for decoration.

## Contributing

This is an educational project based on the research paper. Feel free to suggest improvements or report issues.

## License

Educational use - based on the paper "From Entropy to Epiplexity" (2025)

## Acknowledgments

Created as an interactive companion to the research paper on epiplexity and information theory for computationally bounded intelligence.
