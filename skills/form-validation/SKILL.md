---
name: form-validation
description: >
  Client/server validation, Zod schemas, and accessible error messages.
  Activate when building form validation logic or error handling patterns.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Form Validation

## When to Activate
- Building form validation from scratch
- Adding Zod-based server-side validation
- Making validation errors accessible
- React Hook Form integration

## Core Patterns

- **Validate on blur, not keypress**: Immediate keystroke errors are frustrating — wait for focus loss
- **Show errors after submit**: First submission shows all errors; subsequent blur shows per-field
- **Zod server schemas**: Same schema used for API validation and frontend type inference
- **React Hook Form**: `register`, `handleSubmit`, `formState.errors` — minimal re-renders
- **Accessible errors**: `aria-invalid="true"` + `aria-describedby` pointing to error element
- **Error summary**: For multi-field forms, list all errors at top of form when submitted
- **Real-time feedback**: Password strength meter, username availability check — UX enhancements
- **File validation**: Check type (`file.type.startsWith('image/')`) and size before upload
- **Server error display**: Map server validation errors to form field errors via `setError()`
- **Dirty state guard**: Warn before leaving page with unsaved changes — `beforeunload` event

## Example Usage

```typescript
// Zod schema (shared client/server)
import { z } from 'zod';

export const RegisterSchema = z.object({
  name: z.string().min(2, 'Name must be at least 2 characters'),
  email: z.string().email('Enter a valid email address'),
  password: z.string()
    .min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Must include an uppercase letter')
    .regex(/[0-9]/, 'Must include a number'),
  confirmPassword: z.string(),
}).refine(data => data.password === data.confirmPassword, {
  message: 'Passwords must match',
  path: ['confirmPassword'],
});

export type RegisterInput = z.infer<typeof RegisterSchema>;
```

```tsx
// React Hook Form integration
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

function RegisterForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<RegisterInput>({
    resolver: zodResolver(RegisterSchema)
  });

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          type="email"
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? 'email-error' : undefined}
          {...register('email')}
        />
        {errors.email && (
          <p id="email-error" role="alert">{errors.email.message}</p>
        )}
      </div>
    </form>
  );
}
```

## Key Principles
1. Never trust client-side validation alone — always validate on the server with same schema
2. Error messages must be specific: "Email is invalid" not "Field is required"
3. Use `aria-live` region for dynamically appearing errors — screen readers announce them
4. File size limits must be enforced server-side — client checks are for UX only
5. Clear validation state when users correct an error — don't keep showing resolved errors
