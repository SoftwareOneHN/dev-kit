---
name: typescript-api-patterns
description: API integration patterns — fetch wrapper, BFF architecture, response validation, TanStack Query, optimistic updates.
---

# API Integration Patterns

**IMPORTANT:** All API calls from client MUST go through BFF (Backend for Frontend).
- Next.js: client calls `/api/*` routes → route handler proxies to backend
- Nuxt: client calls `/server/api/*` → server route proxies to backend
- Client NEVER calls backend URL directly (CORS, security, token management)
- Tokens (JWT) only exist server-side (BFF), wrapped with iron-session if needed

## API Client Setup

### Fetch Wrapper (client → BFF)

```ts
// lib/api.ts
const BASE_URL = "/api";

interface RequestOptions extends Omit<RequestInit, "body"> {
  body?: unknown;
  params?: Record<string, string | number | boolean | undefined>;
}

class ApiError extends Error {
  constructor(
    public status: number,
    public statusText: string,
    public data: unknown
  ) {
    super(`API Error: ${status} ${statusText}`);
    this.name = "ApiError";
  }
}

async function request<T>(path: string, options: RequestOptions = {}): Promise<T> {
  const { body, params, headers: customHeaders, ...rest } = options;
  const url = new URL(path, BASE_URL);
  if (params) {
    Object.entries(params).forEach(([key, value]) => {
      if (value !== undefined) url.searchParams.set(key, String(value));
    });
  }
  const headers = new Headers(customHeaders);
  if (body && !headers.has("Content-Type")) {
    headers.set("Content-Type", "application/json");
  }
  const response = await fetch(url, {
    ...rest,
    headers,
    body: body ? JSON.stringify(body) : undefined,
  });
  if (!response.ok) {
    const data = await response.json().catch(() => null);
    throw new ApiError(response.status, response.statusText, data);
  }
  if (response.status === 204) return undefined as T;
  return response.json() as Promise<T>;
}

export const api = {
  get: <T>(path: string, params?: RequestOptions["params"]) =>
    request<T>(path, { method: "GET", params }),
  post: <T>(path: string, body?: unknown) =>
    request<T>(path, { method: "POST", body }),
  put: <T>(path: string, body?: unknown) =>
    request<T>(path, { method: "PUT", body }),
  patch: <T>(path: string, body?: unknown) =>
    request<T>(path, { method: "PATCH", body }),
  delete: <T>(path: string) =>
    request<T>(path, { method: "DELETE" }),
};
```

## Response Validation

Always validate API responses at the boundary:

```ts
// lib/api-schemas.ts
import { z } from "zod";

const userSchema = z.object({
  id: z.string().uuid(),
  name: z.string(),
  email: z.string().email(),
  role: z.enum(["admin", "user", "editor"]),
  createdAt: z.string().datetime(),
});

export type User = z.infer<typeof userSchema>;

const paginatedSchema = <T extends z.ZodType>(itemSchema: T) =>
  z.object({
    data: z.array(itemSchema),
    meta: z.object({
      total: z.number(),
      page: z.number(),
      pageSize: z.number(),
      totalPages: z.number(),
    }),
  });

export const paginatedUsersSchema = paginatedSchema(userSchema);
```

## Cancellation

```ts
export function useSearch(query: string) {
  return useQuery({
    queryKey: ["search", query],
    queryFn: async ({ signal }) => {
      const response = await fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal });
      if (!response.ok) throw new Error("Search failed");
      return response.json();
    },
    enabled: query.length >= 2,
  });
}
```

## Optimistic Updates

```tsx
export function useToggleFavorite() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (userId: string) => api.post(`/users/${userId}/favorite`),
    onMutate: async (userId) => {
      await queryClient.cancelQueries({ queryKey: ["users"] });
      const previous = queryClient.getQueryData<User[]>(["users"]);
      queryClient.setQueryData<User[]>(["users"], (old) =>
        old?.map((user) =>
          user.id === userId ? { ...user, isFavorite: !user.isFavorite } : user
        )
      );
      return { previous };
    },
    onError: (_err, _userId, context) => {
      if (context?.previous) queryClient.setQueryData(["users"], context.previous);
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ["users"] });
    },
  });
}
```

## General Rules

- **All calls go through BFF** — never call backend directly from client
- **Type everything**: API responses, request bodies, error shapes
- **Validate at boundary**: Zod parse on API responses before using
- **Handle all states**: loading, error, empty, success
- **Cancellation**: pass `signal` to fetch for cancellable requests
- **No secrets in client**: API keys server-side only
- **Error class**: typed `ApiError` with status + data
- **Retry**: let TanStack Query handle retries (default 3 for queries)
- **Cache keys**: hierarchical, predictable, invalidatable
- **Optimistic updates**: only for high-confidence mutations (toggle, delete)
- **Tokens**: never stored client-side. BFF handles auth via iron-session
