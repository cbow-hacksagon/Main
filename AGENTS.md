# AGENTS.md - Repository Guide

## Project Overview

This repo contains two separate projects:

| Project | Description | Package Manager |
|---------|-------------|-----------------|
| `copilotkit-app/` | Turborepo monorepo: Next.js app + LangGraph Python agent + MCP server | pnpm |
| `frontend/` | Standalone Next.js 15 app (patient registry + AI chat) | npm |

## Build / Lint / Test Commands

### `frontend/` (standalone Next.js app)

```bash
cd frontend
npm install              # Install dependencies
npm run dev              # Start dev server (Next.js 15)
npm run build            # Production build
npm run start            # Start production server
npm run lint             # Run ESLint
npm run test             # Run all tests (Vitest)
npm run test:watch       # Run tests in watch mode
npx vitest run <path>    # Run a single test file
npx vitest run -t "pattern"  # Run tests matching a pattern
```

### `copilotkit-app/` (Turborepo monorepo)

```bash
cd copilotkit-app
pnpm install             # Install dependencies (all workspaces)
pnpm dev                 # Start all apps (app + agent + mcp)
pnpm dev:app             # Start Next.js frontend only (port 3000)
pnpm dev:agent           # Start LangGraph agent only (port 8123)
pnpm dev:mcp             # Start MCP server only
pnpm build               # Build all apps
pnpm lint                # Lint all apps
pnpm clean               # Clean build artifacts
```

## Architecture

### `frontend/` structure
```
frontend/
├── app/                    # Next.js App Router
│   ├── page.tsx            # Home (doctor dashboard)
│   ├── layout.tsx          # Root layout (dark theme, analytics)
│   ├── chat/               # AI chat pages (per-patient)
│   ├── login/              # Auth pages
│   └── api/copilotkit/     # CopilotKit API route (LangGraph agent proxy)
├── components/             # React components (PascalCase)
│   ├── ui/                 # shadcn/ui primitives
│   └── copilotkit/         # CopilotKit chat components
├── hooks/                  # Custom hooks (use-*.ts)
├── lib/                    # Utilities (cn, copilotkit config)
├── utils/                  # Supabase client setup
├── __tests__/              # Vitest tests
│   ├── setup.ts            # Test setup (jest-dom, mocks)
│   ├── mocks/              # MSW and module mocks
│   └── *.test.tsx          # Test files
└── styles/                 # Global CSS
```

### `copilotkit-app/` structure
```
copilotkit-app/
├── apps/
│   ├── app/                # Next.js frontend (CopilotKit showcase)
│   ├── agent/              # LangGraph Python agent
│   └── mcp/                # MCP server
└── turbo.json              # Turborepo config
```

## Code Style & Conventions

### TypeScript
- **Strict mode** enabled (`strict: true` in tsconfig.json)
- Use `interface` for props and public types, `type` for unions/intersections
- Avoid `any` where possible; prefer typed interfaces or Zod schemas
- Path alias: `@/*` maps to project root (e.g., `@/components/ui/button`)

### Imports
- Order: React/Next builtins → third-party → internal `@/` imports
- Use named exports for components and hooks; default exports for page components
- Destructure imports from shadcn/ui: `import { Button } from "@/components/ui/button"`

### Formatting
- 2-space indentation
- Semicolons used consistently
- Double quotes for JSX attributes, single quotes for JS/TS strings (mixed in codebase; follow surrounding file)
- Trailing commas in multi-line objects/arrays

### Naming Conventions
- **Components**: PascalCase (`PatientProfile`, `AddPatientModal`)
- **Hooks**: camelCase with `use-` prefix (`use-toast.ts`, `use-mobile.ts`)
- **Files**: PascalCase for components, kebab-case for utilities
- **CSS classes**: Tailwind utility classes via `cn()` helper from `@/lib/utils`

### Components
- Use `"use client"` directive at top for client components
- Functional components with `function` keyword (not arrow functions)
- Props typed via interfaces: `interface ComponentProps { ... }`
- Use `React.ReactNode` for children type
- shadcn/ui components for UI primitives (Radix-based)

### Styling
- **TailwindCSS 4** with CSS variables for theming
- Dark mode default (`className="dark"` on root html)
- Use `cn()` utility for conditional class merging: `cn(baseClass, condition && activeClass)`
- Heavy use of custom design tokens: `bg-card`, `text-foreground`, `border-border`, `bg-primary`
- Rounded corners are large: `rounded-[40px]`, `rounded-2xl`, `rounded-3xl`

### State Management
- React `useState`/`useEffect` for local state
- Supabase client via `createClient()` from `@/utils/supabase/client`
- CopilotKit v2 agent state pattern: `useAgent()` hook for reading/writing agent state
- Framer Motion (`motion`, `AnimatePresence`) for page/component transitions

### Error Handling
- try/catch with typed error: `catch (err: any)`
- Log errors with `console.error`
- Show user-facing errors via `alert()` (consider upgrading to `sonner` toasts)
- Validate auth state before API calls: `if (!user) throw new Error("Not authenticated")`

### Testing (Vitest)
- Test files: `__tests__/**/*.test.{ts,tsx}`
- Testing library: `@testing-library/react` + `@testing-library/jest-dom`
- Environment: `jsdom` with globals enabled
- Mock CopilotKit modules in `__tests__/mocks/copilotkit.tsx`
- Mock `next/image` when needed: `vi.mock('next/image', ...)`
- Use `describe`/`it`/`expect` blocks with `beforeEach` for mock resets

## Environment Variables

### `frontend/`
- `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Supabase config
- `LANGGRAPH_DEPLOYMENT_URL` / `LANGSMITH_API_KEY` - Agent connection

### `copilotkit-app/`
- `OPENAI_API_KEY` - Required for LangGraph agent

## Key Patterns

1. **CopilotKit v2 agent state**: State lives in the Python agent, frontend reads via `agent.state` and writes via `agent.setState()`
2. **Supabase for data**: Direct client-side queries with RLS; createClient from utils
3. **shadcn/ui**: All UI primitives from `@/components/ui/`, styled with Tailwind
4. **Framer Motion**: Used for page transitions, sidebar animations, and tab switching
