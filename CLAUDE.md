# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

All commands run from the `uigen/` directory.

```bash
npm run setup        # First-time: installs deps, generates Prisma client, runs migrations
npm run dev          # Start dev server (Turbopack) at localhost:3000
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run all Vitest tests
npm run test -- --reporter=verbose src/lib/transform  # Run a specific test file/folder
npm run db:reset     # Drop and re-run all migrations (destroys local data)
npx prisma migrate dev --name <name>  # Create a new migration after schema change
npx prisma generate  # Regenerate Prisma client after schema change (output: src/generated/prisma)
```

The `dev` script requires `NODE_OPTIONS='--require ./node-compat.cjs'` — this is already baked into all package.json scripts, do not strip it.

## Architecture

### Virtual File System

The core abstraction is `VirtualFileSystem` ([src/lib/file-system.ts](src/lib/file-system.ts)) — an in-memory tree of `FileNode` objects. No generated files are written to disk. The VFS is serialized as `Record<string, FileNode>` for network transport and stored as a JSON string in the `Project.data` column.

The VFS is exposed to React via `FileSystemContext` ([src/lib/contexts/file-system-context.tsx](src/lib/contexts/file-system-context.tsx)), which also handles AI tool calls that mutate it.

### AI Generation Pipeline

1. **API route** ([src/app/api/chat/route.ts](src/app/api/chat/route.ts)) receives the chat messages + serialized VFS from the client and streams responses back using Vercel AI SDK's `streamText`.
2. **Model** ([src/lib/provider.ts](src/lib/provider.ts)): uses `claude-haiku-4-5` via `@ai-sdk/anthropic` when `ANTHROPIC_API_KEY` is set; falls back to a `MockLanguageModel` that returns static component code without an API key.
3. **Tools** exposed to the model:
   - `str_replace_editor` — `create`, `str_replace`, `insert` commands on the VFS
   - `file_manager` — `rename`, `delete` commands on the VFS
4. **System prompt** ([src/lib/prompts/generation.tsx](src/lib/prompts/generation.tsx)): instructs the model to always create `/App.jsx` as the entry point, use `@/` import aliases, and style with Tailwind.

### Live Preview

`PreviewFrame` ([src/components/preview/PreviewFrame.tsx](src/components/preview/PreviewFrame.tsx)) renders an `<iframe srcdoc>` that is rebuilt whenever `refreshTrigger` changes. The pipeline in [src/lib/transform/jsx-transformer.ts](src/lib/transform/jsx-transformer.ts):
- Transforms JSX/TSX files with Babel Standalone
- Converts each file into a blob URL
- Builds an ES import map (`<script type="importmap">`) that maps local paths and `@/` aliases to blob URLs, and maps unknown third-party packages to `https://esm.sh/<package>`
- Injects Tailwind CSS via CDN script tag

The preview always looks for `/App.jsx` as the entry point (falls back to `/App.tsx`, `/index.jsx`, etc.).

### Authentication

JWT-based auth stored in an HTTP-only cookie (`auth-token`). Core logic in [src/lib/auth.ts](src/lib/auth.ts). `JWT_SECRET` env var defaults to a hardcoded dev string. Passwords are hashed with bcrypt.

Middleware ([src/middleware.ts](src/middleware.ts)) protects routes. Anonymous users can generate components without signing in; their work is tracked in localStorage via [src/lib/anon-work-tracker.ts](src/lib/anon-work-tracker.ts) and offered to be saved on sign-up.

### Data Model

Prisma + SQLite (`prisma/dev.db`). Schema at [prisma/schema.prisma](prisma/schema.prisma):
- `User` — email + bcrypt password
- `Project` — belongs to optional `User`; stores chat history as `messages` (JSON string) and VFS snapshot as `data` (JSON string)

Projects are saved at the end of each streaming response in the API route's `onFinish` callback, only when the user is authenticated.

### Routing

- `/` — anonymous workspace (no project persistence) or redirect to most recent project for authenticated users
- `/[projectId]` — authenticated project workspace; loads saved messages and VFS from DB

Both routes render `MainContent` ([src/app/main-content.tsx](src/app/main-content.tsx)), which wraps the three-panel layout (chat / code editor / preview) in `FileSystemProvider` and `ChatProvider`.

### Path Aliases

TypeScript `@/` maps to `src/`. The same alias is replicated at runtime in the VFS import map so components can use `@/components/Foo` in their generated code.
