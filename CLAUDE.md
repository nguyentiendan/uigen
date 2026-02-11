# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It uses Claude AI to generate React components in a virtual file system, with real-time preview capabilities using a custom JSX transformer and import map system.

## Development Commands

```bash
# Setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (with turbopack)
npm run dev

# Development server (daemon mode, logs to logs.txt)
npm run dev:daemon

# Build for production
npm run build

# Start production server
npm start

# Run tests
npm test

# Lint
npm lint

# Database operations
npm run db:reset  # Reset database
npx prisma generate  # Regenerate Prisma client after schema changes
npx prisma migrate dev  # Create and apply new migrations
```

## Testing

- Uses Vitest with jsdom environment for component testing
- Test files use `.test.tsx` or `.test.ts` extension
- Run single test: `npm test -- <test-file-path>`
- Tests are colocated in `__tests__` directories next to their source files

## Core Architecture

### Virtual File System (VFS)

The application uses a virtual file system (`src/lib/file-system.ts`) that exists entirely in memory:

- **VirtualFileSystem class**: Manages a tree structure of files/directories with Map-based storage
- **Serialization**: VFS state serializes to/from JSON for database persistence
- **Context**: `FileSystemProvider` (`src/lib/contexts/file-system-context.tsx`) wraps the app and provides VFS access via React context
- **No disk I/O**: All file operations are in-memory; nothing is written to the actual file system

### AI Integration & Tool System

The chat API (`src/app/api/chat/route.ts`) integrates with Claude using the Vercel AI SDK:

- **Tools**: Two AI tools allow Claude to manipulate the VFS:
  - `str_replace_editor` (`src/lib/tools/str-replace.ts`): Create files, replace strings, insert lines
  - `file_manager` (`src/lib/tools/file-manager.ts`): Rename and delete files/directories
- **System prompt**: `src/lib/prompts/generation.tsx` instructs the AI to create React components using Tailwind CSS
- **Mock provider**: If `ANTHROPIC_API_KEY` is not set, a mock provider (`src/lib/provider.ts`) generates static demo components
- **Streaming**: Uses `streamText()` with tool calling and multi-step agentic workflow (up to 40 steps)
- **Prompt caching**: System prompt uses Anthropic's ephemeral cache control for efficiency

### JSX Transformation & Preview System

The preview frame (`src/components/preview/PreviewFrame.tsx`) renders React components in an isolated iframe:

1. **Transform**: `src/lib/transform/jsx-transformer.ts` uses Babel Standalone to:
   - Compile JSX/TSX to JavaScript
   - Create blob URLs for each transformed module
   - Detect and handle CSS imports
   - Generate import maps for ES modules
   - Create placeholder modules for missing dependencies
2. **Import Map**: Maps bare module specifiers (e.g., `react`) to CDN URLs (esm.sh) and local modules to blob URLs
3. **@/ alias**: The system supports `@/` imports which resolve to the root of the VFS (e.g., `@/components/Button` → `/components/Button.jsx`)
4. **HTML Generation**: Creates a complete HTML document with:
   - Tailwind CDN for styling
   - Import map as `<script type="importmap">`
   - Error boundary for runtime errors
   - Syntax error display for transform failures
5. **Entry point**: `/App.jsx` is the default entry point; all projects must export a React component from this file

### Database Schema

**IMPORTANT**: The database schema is defined in `prisma/schema.prisma`. Reference this file anytime you need to understand the structure of data stored in the database.

- **Database**: Prisma with SQLite
  - Output directory: `src/generated/prisma` (custom location)
  - After schema changes, run: `npx prisma generate` then `npx prisma migrate dev`

**Models**:
```prisma
User {
  id: String (cuid)
  email: String (unique)
  password: String (bcrypt hashed)
  createdAt, updatedAt: DateTime
  projects: Project[] (one-to-many)
}

Project {
  id: String (cuid)
  name: String
  userId: String? (nullable - supports anonymous)
  messages: String (JSON array)
  data: String (serialized VFS JSON)
  createdAt, updatedAt: DateTime
  user: User? (cascade delete)
}
```

**Data Flow**:
- Projects auto-save to database on chat completion (via `onFinish` hook in chat API)
- Authenticated users: projects persist with userId
- Anonymous users: work saved in sessionStorage until sign-up/sign-in

### Authentication System

**Architecture**:
- **JWT-based sessions** using `jose` library ([src/lib/auth.ts](src/lib/auth.ts))
  - HS256 signed tokens with 7-day expiration
  - Stored in HTTP-only cookies (`auth-token`)
  - Secure in production, lax SameSite policy
  - JWT secret from `JWT_SECRET` env var (defaults to 'development-secret-key')

**Components**:
- UI: `src/components/auth/` - AuthDialog, SignInForm, SignUpForm
- Hook: `src/hooks/use-auth.ts` - Client-side auth methods
- Actions: `src/actions/index.ts` - Server actions for signUp, signIn, signOut, getUser
- Middleware: `src/middleware.ts` - Protects `/api/projects` and `/api/filesystem` routes (returns 401 if unauthenticated)

**Password Security**:
- Hashed with bcrypt (10 rounds)
- Minimum 8 characters required
- Verified using bcrypt.compare()

**Anonymous User Support**:
- Users can work without signing up
- Anonymous work tracked in sessionStorage ([src/lib/anon-work-tracker.ts](src/lib/anon-work-tracker.ts))
- On sign up/in: anonymous work migrates to new project automatically
- Projects can have `userId: null` for anonymous sessions

## Key Patterns

### File Paths
- All VFS paths start with `/` (root-relative)
- Path normalization handles edge cases (trailing slashes, multiple slashes)
- The `@/` alias is a convention for importing from VFS root (e.g., `import Foo from '@/components/Foo'`)

### Component Generation Workflow
1. User sends chat message
2. AI receives system prompt + conversation history + serialized VFS
3. AI uses tools to create/modify files in VFS
4. Tool calls trigger context updates via `handleToolCall`
5. VFS changes automatically update preview frame
6. Final state persists to database when authenticated

### Preview Rendering
- Uses ES modules with import maps for browser-native module resolution
- Each file transforms to a blob URL
- Third-party packages resolve to esm.sh CDN
- Tailwind CSS loads from CDN; custom CSS concatenates into inline styles
- Syntax errors display in styled error UI; runtime errors caught by ErrorBoundary

## Project Structure Notes

- `src/app/` - Next.js App Router pages and API routes
- `src/components/` - React components organized by feature (auth, chat, editor, preview, ui)
- `src/lib/` - Core utilities, contexts, and tools
- `src/actions/` - Next.js Server Actions for database operations
- `src/generated/prisma/` - Auto-generated Prisma client (don't edit)
- `prisma/` - Database schema and migrations

## Environment Variables

```bash
# Optional: Anthropic API key (uses mock provider if not set)
ANTHROPIC_API_KEY=your-api-key-here

# JWT secret for auth (defaults to 'development-secret-key')
JWT_SECRET=your-secret-key
```

## Important Constraints

- **No HTML files**: The system only uses JSX/TSX. `/App.jsx` is the entry point.
- **Imports use @/ alias**: All local imports should use `@/` prefix (e.g., `@/components/Button`)
- **Styling with Tailwind**: Use Tailwind CSS classes, not inline styles or CSS-in-JS
- **Entry point requirement**: Every project must have `/App.jsx` with a default export
- **Virtual-only**: The VFS doesn't interact with the actual file system; all operations are in-memory

## Coding Style Preferences

- **Comments**: Use comments sparingly. Only comment complex code where the logic isn't self-evident.
