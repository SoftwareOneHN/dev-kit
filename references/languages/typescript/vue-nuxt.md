---
name: typescript-vue-nuxt
description: Vue 3/Nuxt patterns — Composition API, Pinia, component structure, state management.
---

# Vue / Nuxt Patterns

## Vue Rules

- `<script setup lang="ts">` — always
- Composition API only, no Options API
- `defineProps` with type-only syntax: `defineProps<{ title: string }>()`
- `defineEmits` with type-only syntax
- `computed()` for derived state
- `watch()` / `watchEffect()` — prefer `watchEffect` when old value not needed
- Template refs: `useTemplateRef()` (Vue 3.5+) or `ref<HTMLElement | null>(null)`

## State Management

| State Type | Solution |
|---|---|
| Local UI (toggle, input) | `ref()` / `reactive()` |
| Derived | `computed()` |
| Shared/Global | Pinia |
| Server/Remote | `useFetch` (Nuxt) / TanStack Query |
| URL state | `useRoute().query` |
| Form | VeeValidate + Zod |

### Pinia Rules

- Setup syntax (composition) over options syntax
- 1 store per domain concern
- `ref()` for state, `computed()` for getters, plain functions for actions
- Persist only what needs to survive refresh
- Destructure with `storeToRefs()` for reactive state
- Actions called directly: `authStore.logout()`
- File naming: `use-[domain]-store.ts`

### Pinia Store Example

```ts
// stores/use-auth-store.ts
import { defineStore } from "pinia";
import { computed, ref } from "vue";
import type { User } from "@/types/user";

export const useAuthStore = defineStore("auth", () => {
  const user = ref<User | null>(null);
  const isAuthenticated = computed(() => user.value !== null);

  function login(userData: User) {
    user.value = userData;
  }

  function logout() {
    user.value = null;
  }

  return { user, isAuthenticated, login, logout };
});
```

### Nuxt useFetch Example

```vue
<script setup lang="ts">
import type { User } from "@/types/user";

const { data: users, status, error } = await useFetch<User[]>("/api/users", {
  key: "users",
});
</script>

<template>
  <div v-if="status === 'pending'">Loading...</div>
  <div v-else-if="error">Error: {{ error.message }}</div>
  <UserList v-else-if="users" :users="users" />
  <EmptyState v-else />
</template>
```

## Component Structure

```vue
<!-- user-profile-card.vue -->
<script setup lang="ts">
import { computed } from "vue";
import { cn } from "@/lib/utils";
import Avatar from "@/components/ui/Avatar.vue";
import type { User } from "@/types/user";

interface Props {
  user: User;
  isCompact?: boolean;
  class?: string;
}

const props = withDefaults(defineProps<Props>(), {
  isCompact: false,
});

const emit = defineEmits<{
  follow: [userId: string];
}>();

const displayName = computed(() => props.user.name || "Anonymous");

function handleFollow() {
  emit("follow", props.user.id);
}
</script>

<template>
  <div v-if="isCompact" :class="cn('flex items-center gap-2', props.class)">
    <Avatar :src="user.avatar" :alt="displayName" size="sm" />
    <span class="text-sm font-medium">{{ displayName }}</span>
  </div>

  <article v-else :class="cn('rounded-lg border p-4', props.class)">
    <div class="flex items-center gap-3">
      <Avatar :src="user.avatar" :alt="displayName" size="md" />
      <div>
        <h3 class="font-semibold">{{ displayName }}</h3>
        <p class="text-sm text-muted-foreground">{{ user.bio }}</p>
      </div>
    </div>
    <button type="button" class="mt-3 w-full rounded-md bg-primary px-3 py-1.5 text-sm text-primary-foreground" @click="handleFollow">
      Follow
    </button>
  </article>
</template>
```

## Component Rules

- `defineProps<T>()` type-only syntax
- `withDefaults()` for default values
- `defineEmits<T>()` typed emissions
- `computed()` for derived values
- Functions: plain `function` declaration (hoisted, readable)
- Template: `v-if`/`v-else` over ternary when complex
- No `this` — everything is top-level in setup

## Styling

- **Tailwind CSS 4** — utility-first
- Equivalent headless libraries: Radix Vue, Headless UI
- Customize via Tailwind, don't override with CSS
- Accessible by default (ARIA, keyboard nav, focus management)
- Responsive: mobile-first approach
- Dark mode: CSS variables + Tailwind `dark:` variant
