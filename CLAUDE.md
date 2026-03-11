# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

OpenCode is an open-source, provider-agnostic AI coding agent with CLI, web, and desktop interfaces. Built with Bun, SolidJS, and the Vercel AI SDK.

## Common Commands

```bash
# Install dependencies
bun install

# Run CLI in development mode
bun dev                    # runs against packages/opencode directory
bun dev <directory>        # runs against specified directory
bun dev .                  # runs against repo root

# Build standalone executable
./packages/opencode/script/build.ts --single

# Type checking
bun typecheck              # runs across all packages via turbo

# Tests (run from packages/opencode)
bun run --cwd packages/opencode test

# Web app development
bun run --cwd packages/app dev

# Desktop app development (requires Tauri/Rust)
bun run --cwd packages/desktop tauri dev

# Regenerate SDK after API changes
./script/generate.ts
```

## Architecture

Monorepo using Bun workspaces and Turbo:

- **packages/opencode** - Core CLI, server, and business logic
  - `src/agent/` - Agent implementations and prompts
  - `src/provider/` - AI provider integrations (Anthropic, OpenAI, Google, Bedrock, Azure, Groq, Mistral, etc.)
  - `src/cli/cmd/tui/` - Terminal UI (SolidJS + opentui)
  - `src/server/` - HTTP server
  - `src/lsp/` - Language Server Protocol support
  - `src/mcp/` - Model Context Protocol
  - `src/tool/` - Agent tools
- **packages/app** - Shared web UI components (SolidJS, Vite, Tailwind)
- **packages/desktop** - Native desktop app (Tauri wrapper)
- **packages/console/** - Backend console system (Drizzle ORM, PlanetScale)
- **packages/sdk/js** - JavaScript SDK
- **packages/plugin** - Plugin system (`@opencode-ai/plugin`)

## Style Guide

- Avoid `let` - use `const` with ternaries or early returns
- Avoid `else` statements - prefer early returns
- Avoid `try`/`catch` - prefer `.catch()`
- Avoid unnecessary destructuring - use `obj.a` instead of `const { a } = obj`
- Avoid `any` type - use precise types
- Prefer single-word variable names when descriptive
- Use Bun APIs (e.g., `Bun.file()`) when applicable
- Keep logic in one function unless reusable

## PR Conventions

- All PRs must reference an existing issue (`Fixes #123`)
- Use conventional commit titles: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`
- Optional scope: `feat(opencode):`, `fix(app):`
- UI changes require screenshots/videos
- Logic changes require verification explanation

## Debugging

```bash
# Debug server separately
bun run --inspect=ws://localhost:6499/ ./src/index.ts serve --port 4096
# Then attach TUI
opencode attach http://localhost:4096

# Debug TUI
bun run --inspect=ws://localhost:6499/ --conditions=browser ./src/index.ts

# Use spawn mode for breakpoints in server code from TUI
bun dev spawn
```
