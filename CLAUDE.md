# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tooling Standards

This project uses specific tools for each language:

### Python
- **Package Manager**: `uv` (not pip, poetry, or pipenv)
- Install dependencies: `uv pip install -r requirements.txt`
- Add dependencies: `uv pip install <package>`
- Run Python: `uv run <script.py>`
- Create venv: `uv venv`

### JavaScript/TypeScript
- **Runtime**: `bun` (not npm, yarn, or pnpm)
- Install dependencies: `bun install`
- Run scripts: `bun run <script>`
- Run files: `bun <file.ts>`
- Add dependencies: `bun add <package>`

### Frontend Framework
- **Framework**: `Svelte` (always use Svelte for frontend development)
- Use SvelteKit for full-stack applications
- Use Svelte with Bun for runtime and package management

### Rust
- **Build system**: `cargo`
- Build: `cargo build`
- Run: `cargo run`
- Test: `cargo test`
- Add dependencies: `cargo add <crate>`

### Running Services
- **Always use docker-compose** for running applications and services
- Start services: `docker-compose up`
- Start in background: `docker-compose up -d`
- Stop services: `docker-compose down`
- View logs: `docker-compose logs -f`
- Rebuild: `docker-compose up --build`

## MCP Integration

This project has the GitHub MCP server enabled for repository operations.
