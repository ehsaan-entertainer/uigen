# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Run all tests
npm test

# Run a single test file
npx vitest run src/path/to/__tests__/file.test.tsx

# Lint
npm run lint

# Build
npm run build

# Reset database
npm run db:reset
```

After schema changes, regenerate the Prisma client and migrate:
```bash
npx prisma generate && npx prisma migrate dev
```

## Architecture

UIGen is a Next.js 15 App Router application that uses Claude (via Vercel AI SDK) to generate React components in a virtual file system, previewed live in an iframe.

### Core data flow

1. User types a prompt in `ChatInterface` → sent to `POST /api/chat`
2. `/api/chat/route.ts` calls Claude with two tools: `str_replace_editor` and `file_manager`
3. As Claude streams tool calls, the client's `onToolCall` handler (in `ChatProvider`) mutates the in-memory `VirtualFileSystem`
4. `PreviewFrame` re-renders the iframe by rebuilding an import map from the VFS contents

### Virtual File System (`src/lib/file-system.ts`)

All generated code lives in memory — nothing is written to disk. `VirtualFileSystem` is a `Map<string, FileNode>` tree. It is serialized to plain JSON for HTTP transport (`serialize()` / `deserializeFromNodes()`), and for persistence it is stored as JSON in the SQLite `Project.data` column via Prisma.

### Preview pipeline (`src/lib/transform/jsx-transformer.ts`)

`createImportMap()` takes the VFS file map, transpiles every `.jsx/.tsx` file via `@babel/standalone`, wraps each output in a `Blob` URL, and emits an ES module import map. Third-party packages resolve to `https://esm.sh/<package>`. Missing local imports get auto-generated placeholder modules. `createPreviewHTML()` builds the full HTML document injected into the `<iframe>` in `PreviewFrame`.

### AI tools

- `str_replace_editor` (`src/lib/tools/str-replace.ts`) — create/view/str_replace/insert on VFS files
- `file_manager` (`src/lib/tools/file-manager.ts`) — rename/delete VFS files

The server reconstructs a fresh `VirtualFileSystem` from the serialized `files` payload sent with each request, runs the tools against it, then persists the final state back to the database on `onFinish`.

### State management

Two React contexts power the client:

- **`FileSystemContext`** (`src/lib/contexts/file-system-context.tsx`) — owns the `VirtualFileSystem` instance, exposes CRUD helpers, and handles incoming AI tool calls via `handleToolCall`
- **`ChatContext`** (`src/lib/contexts/chat-context.tsx`) — wraps Vercel AI SDK's `useChat`, wires `body.files` to the serialized VFS, and delegates tool calls to `FileSystemContext`

### Auth

JWT-based sessions stored in an `httpOnly` cookie (`auth-token`). `src/lib/auth.ts` issues/verifies tokens via `jose`. Routes under `/api/projects` and `/api/filesystem` are protected by `src/middleware.ts`. Users can also use the app anonymously; anonymous work is tracked in `src/lib/anon-work-tracker.ts` for later claim after sign-up.

### Provider / mock mode

`src/lib/provider.ts` exports `getLanguageModel()`. When `ANTHROPIC_API_KEY` is absent, it returns `MockLanguageModel`, a hand-coded `LanguageModelV1` implementation that streams static tool calls for demo purposes. The real model is `claude-haiku-4-5`.

### Database

Prisma with SQLite. Schema and migrations live in `prisma/`. Generated client is output to `src/generated/prisma/`. The `Project` model stores `messages` and `data` as JSON strings.

### Testing

Tests use Vitest + jsdom + React Testing Library. Test files live in `__tests__/` directories co-located with source. The `@/` path alias is resolved via `vite-tsconfig-paths`.

## Database

Schema file: `prisma/schema.prisma`. Always check this file when referencing the database schema.

## Code style

Use comments sparingly. Only comment complex or non-obvious logic, especially when code involves database interactions or data transformations.

Max line width is 120 characters.
