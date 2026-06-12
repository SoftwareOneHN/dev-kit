---
name: typescript-react-nextjs
description: React/Next.js patterns — components, state management, server components, App Router conventions.
---

# React / Next.js Patterns

## React Rules

- Functional components only
- Prop drilling > 2 levels → composition, context, or Zustand
- No `useState` for derived state — derive from props/existing state
- Stable unique key for dynamic lists (no array index)
- Extract handlers — no anonymous functions in JSX props
- `React.lazy()` + `Suspense` for heavy components
- No premature `useMemo`/`useCallback` — only when measurable perf issue
- Next.js App Router: prefer Server Components, `'use client'` only when interactivity needed
- Next.js: `loading.tsx`, `error.tsx`, `not-found.tsx` for route segments

## State Management

| State Type | Solution |
|---|---|
| Local UI (toggle, input) | `useState` |
| Derived | Compute inline |
| Shared/Global | Zustand |
| Server/Remote | TanStack Query / RSC |
| URL state | `useSearchParams` |
| Form | React Hook Form + Zod |

### Zustand Rules

- 1 store per domain concern (auth, cart, ui)
- Selectors: always select minimal slice
- Actions inside store, not in components
- `devtools` middleware in dev
- `persist` only for data that survives refresh
- No async logic in store — fetch in hook, then call store action
- File naming: `use-[domain]-store.ts`

### Zustand Store Example

```tsx
// stores/use-auth-store.ts
import { create } from "zustand";
import type { User } from "@/types/user";

interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  login: (user: User) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  isAuthenticated: false,
  login: (user) => set({ user, isAuthenticated: true }),
  logout: () => set({ user: null, isAuthenticated: false }),
}));
```

### TanStack Query Example

```tsx
// hooks/use-users.ts
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { api } from "@/lib/api";
import type { User, CreateUserInput } from "@/types/user";

export function useUsers() {
  return useQuery({
    queryKey: ["users"],
    queryFn: () => api.get<User[]>("/users"),
  });
}

export function useCreateUser() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (input: CreateUserInput) => api.post<User>("/users", input),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["users"] });
    },
  });
}
```

## Component Structure

```tsx
// user-profile-card.tsx
import { cn } from "@/lib/utils";
import { Avatar } from "@/components/ui/avatar";
import type { User } from "@/types/user";

interface UserProfileCardProps {
  user: User;
  isCompact?: boolean;
  className?: string;
  onFollow?: (userId: string) => void;
}

export function UserProfileCard({
  user,
  isCompact = false,
  className,
  onFollow,
}: UserProfileCardProps) {
  const handleFollow = () => {
    onFollow?.(user.id);
  };

  if (isCompact) {
    return (
      <div className={cn("flex items-center gap-2", className)}>
        <Avatar src={user.avatar} alt={user.name} size="sm" />
        <span className="text-sm font-medium">{user.name}</span>
      </div>
    );
  }

  return (
    <article className={cn("rounded-lg border p-4", className)}>
      <div className="flex items-center gap-3">
        <Avatar src={user.avatar} alt={user.name} size="md" />
        <div>
          <h3 className="font-semibold">{user.name}</h3>
          <p className="text-sm text-muted-foreground">{user.bio}</p>
        </div>
      </div>
      <button type="button" onClick={handleFollow} className="mt-3 w-full rounded-md bg-primary px-3 py-1.5 text-sm text-primary-foreground">
        Follow
      </button>
    </article>
  );
}
```

## Component Rules

- Props interface right above component, same file
- Destructure props in function signature
- Default values in destructuring (no `defaultProps`)
- Early return for conditional rendering
- `cn()` utility for merging classNames
- `type="button"` explicit for non-submit buttons
- Event handlers: `handle` prefix (`handleClick`, `handleSubmit`)
- No anonymous functions in JSX — extract to named handler

## Styling

- **Tailwind CSS 4** — utility-first
- Extract component when pattern repeats > 3 times
- **Shadcn/ui** (Radix-based) for React projects
- No inline styles unless truly dynamic
- Responsive: mobile-first approach
- Dark mode: CSS variables + Tailwind `dark:` variant
