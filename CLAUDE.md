# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Development server (background, logs to logs.txt)
npm run dev:daemon

# Build
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset database
npm run db:reset
```

**Note:** Scripts use `set NODE_OPTIONS=--require ./node-compat.cjs` for Windows compatibility.

## Environment

Copy `.env` and set:
- `ANTHROPIC_API_KEY` — if empty, the app falls back to `MockLanguageModel` (generates example code without API calls)
- `JWT_SECRET` — auto-generated if not provided in development

## Architecture

### Component Generation Flow

1. User submits a prompt in `ChatInterface`
2. Request hits `/api/chat/route.ts` (streaming endpoint using Vercel AI SDK); `maxSteps` is 40 for real model, 4 for mock; system prompt uses Anthropic prompt caching (`cacheControl: "ephemeral"`)
3. The AI model (Anthropic `claude-haiku-4-5` or Mock) receives the system prompt from `src/lib/prompts/generation.tsx`
4. Claude calls two tools to manipulate the virtual file system:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — creates/edits files
   - `file_manager` (`src/lib/tools/file-manager.ts`) — renames/deletes files
5. `VirtualFileSystem` (`src/lib/file-system.ts`) applies changes in-memory
6. Results are persisted to SQLite (via Prisma) as JSON in `Project.data`
7. `PreviewFrame` triggers the preview rendering pipeline (see below)

### Preview Rendering Pipeline

`src/lib/transform/jsx-transformer.ts` handles all client-side rendering:
- **`transformJSX`** — transpiles `.tsx`/`.jsx` files via Babel Standalone (TypeScript + React presets)
- **`createImportMap`** — builds a browser import map: each file becomes a blob URL; third-party packages (e.g. `lucide-react`) are auto-resolved via `https://esm.sh/<package>` at runtime; missing local imports get placeholder stub modules
- **`createPreviewHTML`** — assembles the full iframe HTML with the import map, Tailwind CDN, collected CSS, and a React error boundary; syntax errors are displayed inline

The entry point for the preview is always `/App.jsx` or `/App.tsx`.

### State Management

Two React Contexts drive the UI:

- **`ChatContext`** (`src/lib/contexts/chat-context.tsx`) — wraps Vercel AI SDK's `useChat`, handles AI tool-call results, and syncs messages/file system to the database
- **`FileSystemContext`** (`src/lib/contexts/file-system-context.tsx`) — exposes the current virtual file system, selected file, and edit operations to all components

### Routing

- `src/app/page.tsx` — redirects authenticated users to their most recent project (or creates one); renders `MainContent` with `user=null` for anonymous users
- `src/app/[projectId]/` — dynamic route for individual projects
- `src/actions/` — Next.js server actions for auth (sign-up, sign-in, sign-out) and project mutations

### Layout

`src/app/main-content.tsx` renders three resizable panels:
- Left: Chat (`ChatInterface` → `MessageList` + `MessageInput`)
- Right top/bottom toggle: **Preview** (`PreviewFrame`) ↔ **Code** (`FileTree` + `CodeEditor`)

### Database

Prisma + SQLite. Prisma client is generated to `src/generated/prisma` (not the default location). Two models:
- `User` — email/password auth (bcrypt), JWT sessions via `src/lib/auth.ts`
- `Project` — stores serialized chat messages (`messages: JSON string`) and file system state (`data: JSON string`); `userId` is optional to support anonymous projects

Anonymous users can create projects; projects get linked to an account on sign-up. `src/lib/anon-work-tracker.ts` preserves the anonymous session's messages and file system state in `sessionStorage` so work isn't lost during sign-up.

### Virtual File System

`VirtualFileSystem` (`src/lib/file-system.ts`) is a pure in-memory abstraction — no disk I/O. It serializes to/from JSON for storage and is the single source of truth for all generated files.

### Provider Abstraction

`src/lib/provider.ts` returns either the real Anthropic model (`claude-haiku-4-5`) or a `MockLanguageModel`. The mock simulates realistic responses (counter/form/card components) so the app is fully functional without an API key.

## Testing

Tests use Vitest + jsdom + @testing-library/react. Test files live alongside source in `__tests__/` subdirectories. The `vitest.config.mts` sets up the jsdom environment and path aliases.

## Key Path Alias

`@/*` maps to `src/*` — use this for all internal imports.
