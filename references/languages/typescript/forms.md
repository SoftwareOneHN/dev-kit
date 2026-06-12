---
name: typescript-forms
description: Form patterns — React Hook Form + Zod, VeeValidate + Zod, Next.js Server Actions.
---

# Form Patterns

## Validation Schema (shared)

Always define validation schema with Zod first — reuse for both client and server.

```ts
// schemas/user.ts
import { z } from "zod";

export const createUserSchema = z.object({
  name: z.string().min(2, "Name must be at least 2 characters"),
  email: z.string().email("Invalid email address"),
  password: z
    .string()
    .min(8, "Password must be at least 8 characters")
    .regex(/[A-Z]/, "Must contain uppercase letter")
    .regex(/[0-9]/, "Must contain number"),
  role: z.enum(["admin", "user", "editor"]),
  bio: z.string().max(500).optional(),
});

export type CreateUserInput = z.infer<typeof createUserSchema>;
```

## React Hook Form + Zod

```tsx
// components/create-user-form.tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { createUserSchema, type CreateUserInput } from "@/schemas/user";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Form, FormControl, FormField, FormItem, FormLabel, FormMessage } from "@/components/ui/form";

interface CreateUserFormProps {
  onSubmit: (data: CreateUserInput) => Promise<void>;
  isLoading?: boolean;
}

export function CreateUserForm({ onSubmit, isLoading = false }: CreateUserFormProps) {
  const form = useForm<CreateUserInput>({
    resolver: zodResolver(createUserSchema),
    defaultValues: { name: "", email: "", password: "", role: "user", bio: "" },
  });

  const handleSubmit = form.handleSubmit(async (data) => {
    await onSubmit(data);
  });

  return (
    <Form {...form}>
      <form onSubmit={handleSubmit} className="space-y-4">
        <FormField control={form.control} name="name" render={({ field }) => (
          <FormItem>
            <FormLabel>Name</FormLabel>
            <FormControl><Input placeholder="John Doe" {...field} /></FormControl>
            <FormMessage />
          </FormItem>
        )} />
        <Button type="submit" disabled={isLoading}>
          {isLoading ? "Creating..." : "Create User"}
        </Button>
      </form>
    </Form>
  );
}
```

### React Form Rules

- Always use `zodResolver` — no manual validation
- `defaultValues` required for all fields (controlled inputs)
- Shadcn `Form` components for consistent styling + accessibility
- Disable submit button during loading
- Show field-level errors via `<FormMessage />`
- No `onChange` handlers for validation — let RHF handle it
- `form.reset()` after successful submission if needed

## Vue (VeeValidate + Zod)

```vue
<script setup lang="ts">
import { useForm } from "vee-validate";
import { toTypedSchema } from "@vee-validate/zod";
import { createUserSchema, type CreateUserInput } from "@/schemas/user";

interface Props {
  isLoading?: boolean;
}

const props = withDefaults(defineProps<Props>(), { isLoading: false });
const emit = defineEmits<{ submit: [data: CreateUserInput] }>();

const { handleSubmit, resetForm } = useForm<CreateUserInput>({
  validationSchema: toTypedSchema(createUserSchema),
  initialValues: { name: "", email: "", password: "", role: "user", bio: "" },
});

const onSubmit = handleSubmit((values) => {
  emit("submit", values);
});
</script>

<template>
  <form class="space-y-4" @submit="onSubmit">
    <FormField v-slot="{ componentField }" name="name">
      <FormItem>
        <FormLabel>Name</FormLabel>
        <FormControl><Input placeholder="John Doe" v-bind="componentField" /></FormControl>
        <FormMessage />
      </FormItem>
    </FormField>
    <Button type="submit" :disabled="isLoading">
      {{ isLoading ? "Creating..." : "Create User" }}
    </Button>
  </form>
</template>
```

### Vue Form Rules

- `toTypedSchema(zodSchema)` — bridge Zod to VeeValidate
- `initialValues` for all fields
- `handleSubmit` wrapper for type-safe submission
- `FormField` with scoped slot for field binding
- Emit typed event — parent handles API call

## Server Actions (Next.js App Router)

```tsx
// app/users/actions.ts
"use server";

import { createUserSchema } from "@/schemas/user";
import { revalidatePath } from "next/cache";

interface ActionResult {
  success: boolean;
  error?: string;
}

export async function createUserAction(formData: FormData): Promise<ActionResult> {
  const raw = Object.fromEntries(formData);
  const parsed = createUserSchema.safeParse(raw);
  if (!parsed.success) {
    return { success: false, error: parsed.error.issues[0].message };
  }
  try {
    await db.user.create({ data: parsed.data });
    revalidatePath("/users");
    return { success: true };
  } catch {
    return { success: false, error: "Failed to create user" };
  }
}
```

## General Form Rules

- Schema-first: define Zod schema → derive TypeScript type → use in form
- Validate on blur + submit (not on every keystroke)
- Show errors inline per field
- Disable submit during loading
- Accessible: labels linked to inputs, error messages with `aria-describedby`
- Progressive enhancement: forms should work without JS when possible
- File uploads: validate type + size client-side before upload
- Multi-step forms: validate per step, persist progress
