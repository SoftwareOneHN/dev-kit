---
name: typescript-core-rules
description: Core TypeScript/frontend rules — bans, type safety, code style, naming, structure, async, security, accessibility.
---

# TypeScript Core Rules

## When Active

Any task touching:
- `*.ts`, `*.tsx`, `*.vue`, `*.js`, `*.jsx` files
- `package.json`, `tsconfig.json`, `nuxt.config.ts`, `next.config.*`, `vite.config.*`
- Frontend components, pages, layouts, composables, hooks, stores

## Framework Priority

Prefer in this order (unless existing project dictates otherwise):
1. **Next.js** (App Router, RSC)
2. **Vue 3 + Nuxt** (Composition API, `<script setup>`)
3. **TanStack Start** (for new projects)

If existing project uses a framework → match it. Don't force migration.

## Absolute Bans

- **No `any`** — use `unknown` + type guard, or specific type
- **No non-null assertion (`!`)** — handle null case explicitly
- **No `as` casting** when `satisfies` or type narrowing works
- **No `var`** — `const` default, `let` when mutation needed
- **No default exports** — named exports only
- **No class components** (React) — functional components only
- **No Options API** (Vue) — Composition API + `<script setup lang="ts">` only
- **No `console.log` in production code** — remove or use proper logger
- **No `eval()`, raw `innerHTML`, `dangerouslySetInnerHTML`** without sanitization
- **No secrets in client code**
- **No raw HTML/JSX** when built component exists — use `<Button>` not `<button>`, `<Input>` not `<input>`. Prefer component library (Shadcn/Radix) first
- **No API/query calls in components** — all data fetching via custom hook/composable. Component only calls hook, never `fetch`/`api.*`/`useFetch` directly
- **No raw `useState`/`ref()` in components** for complex logic (≥2 related states or state + side effect) — extract to custom hook/composable (`use-*.ts`). Single boolean toggle OK inline
- **No raw `<a>` tags** — use `<Link>` (Next.js) or `<NuxtLink>` (Nuxt) for internal nav. External: `<a target="_blank" rel="noopener noreferrer">`

## Type Safety (strict)

- Discriminated unions over optional properties for variants
- `import type` for type-only imports
- `satisfies` over `as` for type assertions
- `readonly` for props/state that don't mutate
- `as const` for literal types
- Zod/Valibot validate at system boundaries (API responses, form input)
- `interface` for object shapes, `type` for unions/intersections/utility types
- `Omit`, `Pick`, `Partial`, `Required` over redefining subsets

## Code Style

- `const` default, `let` when mutation needed
- Early return over nested conditionals
- Template literals over string concat
- Optional chaining (`?.`) + nullish coalescing (`??`)
- `structuredClone()` over JSON parse/stringify deep clone
- Magic values → named constants
- `Map<K,V>` / `Set<V>` for dynamic key collections

## Naming

- File: `kebab-case.tsx` / `kebab-case.vue`
- Component: PascalCase
- Hook/Composable: `use-` prefix file, `use` prefix function (`useAuth`)
- Boolean: `is`/`has`/`should`/`can` prefix
- Type/Interface: PascalCase, NO `I` prefix
- Constants: UPPER_SNAKE_CASE

## Structure

- File > 200 lines → split module
- Component > 100 lines → split sub-component
- Barrel exports (`index.ts`) only at feature boundary
- No circular imports — restructure with shared module
- Import order: external libs → internal modules → types → styles

## Async

- `Promise.all()` for independent promises
- `AbortController` for cancellable operations (fetch, timers)
- Always handle error + loading states
- `await` over `.then()` chains in async functions
- Flatten nested async — extract function or early return

## Security

- No secrets/tokens in client bundle
- Validate all external input (API responses, URL params, form data) with Zod/Valibot
- No sensitive data in URL query params — use POST body or headers
- CSP headers when applicable
- Sanitize user-generated content before rendering
- **No direct backend calls from client** — all API calls through BFF. Client calls BFF route (`/api/*` in Next.js, `/server/api/*` in Nuxt), BFF proxies to backend
- **No tokens exposed to client** — tokens only exist server-side (BFF). Use iron-session (encrypted httpOnly cookie) at BFF layer
- **Env variables**: `NEXT_PUBLIC_*` / `NUXT_PUBLIC_*` for client-accessible values ONLY. All secrets without public prefix → server-only

## Accessibility (a11y)

- Semantic HTML elements (`button`, `nav`, `main`, `article`, etc.)
- ARIA attributes when semantic HTML insufficient
- Keyboard navigation support
- Focus management for modals, dropdowns, dialogs
- Color contrast WCAG AA minimum
- `alt` text for images, `aria-label` for icon buttons
- Skip links for main content

## Error Handling

- Error boundaries (React) / `onErrorCaptured` (Vue) for component errors
- Global error handler for unhandled rejections
- User-friendly error messages — no raw error objects in UI
- Typed errors / Result pattern for control flow
- Always show fallback UI on error — never blank screen

## Performance

- Lazy load routes and heavy components
- Image optimization: `next/image`, `nuxt-image`, or `loading="lazy"`
- Bundle analysis: keep initial bundle small
- No unnecessary re-renders — React DevTools Profiler to verify
- `key` prop strategy for list performance
- Debounce/throttle expensive event handlers

## Testing

- **Vitest** for unit tests
- **Playwright** for E2E
- `userEvent` over `fireEvent` (Testing Library)
- Test behavior, not implementation details
- Mock at boundary (API calls), not internal functions
- Test loading, error, empty states — not just happy path
- No snapshot tests unless intentional
