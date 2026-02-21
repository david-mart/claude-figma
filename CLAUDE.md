# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

**claude-figma** is a Figma plugin / integration powered by the Claude API (Anthropic). It bridges the Figma design environment with Claude's language and vision capabilities — enabling AI-assisted design workflows such as content generation, design critique, component documentation, and more.

> **Status**: Project is in initial setup. This file describes the intended conventions; update it as the codebase evolves.

---

## Repository Structure (Intended)

```
claude-figma/
├── CLAUDE.md                  # This file
├── README.md                  # User-facing documentation
├── package.json               # Dependencies and scripts
├── tsconfig.json              # TypeScript configuration
├── .eslintrc.json             # Linting rules
├── .gitignore
│
├── src/
│   ├── plugin/                # Figma plugin sandbox code (runs inside Figma)
│   │   ├── main.ts            # Plugin entry point (figma.showUI, message handling)
│   │   └── utils.ts           # Figma API helpers
│   │
│   ├── ui/                    # Plugin UI (runs in iframe, talks to plugin via postMessage)
│   │   ├── index.html         # UI entry point
│   │   ├── App.tsx            # Root UI component (if React-based)
│   │   └── components/        # Reusable UI components
│   │
│   ├── api/                   # Claude API integration
│   │   ├── claude.ts          # Anthropic SDK client and helpers
│   │   └── prompts.ts         # Prompt templates and builders
│   │
│   └── types/                 # Shared TypeScript types
│       └── index.ts
│
├── tests/                     # Test files mirroring src/ structure
│   ├── plugin/
│   ├── ui/
│   └── api/
│
└── dist/                      # Build output (gitignored)
```

---

## Development Environment

### Prerequisites

- **Node.js** >= 18
- **npm** >= 9 (or pnpm / yarn — check `package.json` for the lock file in use)
- **Figma Desktop** app (for local plugin development)
- An **Anthropic API key** (set as `ANTHROPIC_API_KEY` in environment or `.env`)

### Initial Setup

```bash
npm install
cp .env.example .env    # then fill in ANTHROPIC_API_KEY
npm run build
```

### Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | Anthropic API key for Claude access |
| `FIGMA_PLUGIN_ID` | No | Figma plugin ID (set after publishing) |

Never commit `.env` files or API keys. They are gitignored.

---

## Common Commands

```bash
# Development (watch mode)
npm run dev

# Production build
npm run build

# Run all tests
npm test

# Run linter
npm run lint

# Fix lint issues automatically
npm run lint:fix

# Type check (without emitting files)
npm run typecheck
```

---

## Architecture Notes

### Figma Plugin Architecture

Figma plugins run in two separate contexts that communicate via `postMessage`:

1. **Plugin sandbox** (`src/plugin/`): Has access to the `figma` global API. Runs in a restricted JS environment — no DOM, no `fetch`, no direct network access. Code here must be synchronous-friendly; async is supported via `figma.clientStorage` and message passing.

2. **Plugin UI** (`src/ui/`): Runs in an iframe with normal browser APIs. Network requests (including Claude API calls) must originate here, not in the sandbox. Results are sent back to the sandbox via `parent.postMessage`.

### Claude API Calls

All calls to the Anthropic API are made from the **UI context** (`src/ui/` or a backend proxy), not from the plugin sandbox.

Use the `@anthropic-ai/sdk` package:

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

const message = await client.messages.create({
  model: "claude-opus-4-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Describe this design component." }],
});
```

- **Default model**: `claude-opus-4-5` (update `src/api/claude.ts` to change globally)
- Keep API keys out of client-side bundles. Use a backend proxy or Figma's server-side plugin features for production.

### Message Passing Pattern

```typescript
// Plugin sandbox → UI
figma.ui.postMessage({ type: "SELECTION_CHANGED", payload: nodeData });

// UI → Plugin sandbox
parent.postMessage({ pluginMessage: { type: "APPLY_TEXT", text: "..." } }, "*");
window.onmessage = (event) => {
  const { type, payload } = event.data.pluginMessage;
  // handle message
};
```

---

## Code Conventions

### TypeScript

- **Strict mode** is enabled. Avoid `any`; use `unknown` and type guards instead.
- All exported functions must have explicit return types.
- Use `interface` for object shapes, `type` for unions/intersections.
- File names use `camelCase.ts` for modules, `PascalCase.tsx` for React components.

### Formatting & Linting

- **Prettier** handles formatting (2-space indent, single quotes, trailing commas).
- **ESLint** enforces code quality. Run `npm run lint` before committing.
- Do not disable ESLint rules inline without a comment explaining why.

### Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add Claude vision support for selected frames
fix: handle empty selection in plugin main
chore: update anthropic sdk to 0.39.0
docs: update CLAUDE.md with build instructions
```

Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `style`, `perf`

### Branches

- `main` — stable, production-ready
- `develop` — integration branch for features
- `feat/<short-description>` — feature branches
- `fix/<short-description>` — bug fix branches
- `claude/<task-id>` — branches created by Claude for automated tasks

---

## Testing

- **Framework**: Vitest (preferred) or Jest
- Tests live in `tests/` mirroring `src/` structure
- Naming: `*.test.ts` or `*.spec.ts`
- Aim for unit tests on all API helpers and utility functions
- Figma API calls should be mocked (Figma provides a `@figma/plugin-typings` package; use manual mocks for `figma` global)

```bash
npm test              # run all tests
npm test -- --watch   # watch mode
npm test -- --coverage
```

---

## Key Dependencies

| Package | Purpose |
|---|---|
| `@anthropic-ai/sdk` | Official Anthropic SDK for Claude API |
| `@figma/plugin-typings` | TypeScript types for the Figma plugin API |
| `typescript` | TypeScript compiler |
| `vite` / `webpack` | Bundler (choose one for the project) |
| `react` + `react-dom` | UI framework (if using React for the plugin UI) |
| `vitest` / `jest` | Testing framework |
| `eslint` + `prettier` | Linting and formatting |

---

## Security Considerations

- **Never** embed `ANTHROPIC_API_KEY` in the plugin's client-side bundle. Figma plugins run client-side and bundles can be inspected.
- For production: proxy API calls through a backend service that holds the key server-side, or use Figma's OAuth / server-side plugin features.
- Validate and sanitize all content from Figma node data before sending to the API.
- Do not log or store user design data beyond the current session without explicit consent.

---

## Working with the Figma API

- Use `figma.currentPage.selection` to get selected nodes.
- Prefer `node.type` narrowing before accessing type-specific properties (e.g., check `node.type === "TEXT"` before accessing `node.characters`).
- Figma API operations that modify the document must run in the plugin sandbox, not the UI.
- Load fonts before modifying text nodes: `await figma.loadFontAsync(node.fontName as FontName)`.

---

## AI Assistant Guidelines

When working in this codebase:

1. **Read before editing**: Always read the relevant source files before making changes.
2. **Figma sandbox restrictions**: Do not add `fetch`, DOM APIs, or Node.js-only modules to `src/plugin/`. These only work in `src/ui/`.
3. **API key safety**: Never write code that exposes `ANTHROPIC_API_KEY` in a client bundle or logs it anywhere.
4. **Type safety**: Maintain strict TypeScript; do not use `as any` to bypass type errors.
5. **Test coverage**: Add or update tests for any logic changes in `src/api/` or `src/plugin/`.
6. **Minimal changes**: Fix the specific issue at hand; avoid unrelated refactoring in the same PR.
7. **Conventional commits**: Use the commit format described above.
8. **Update this file**: If you add new scripts, change the project structure, or introduce new conventions, update `CLAUDE.md` accordingly.
