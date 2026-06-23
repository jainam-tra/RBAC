# RBAC Developer Guide

Simple guide to understand and use RBAC in your app.

## 1. Database Schema

Three main tables control access:

```
role       ← Defines roles (e.g., "admin", "manager")
permission ← Defines actions on resources (e.g., "vendor-invoices_view")
role_permission ← Links roles to permissions
user_role ← Links users to roles
```

### Key Models (from schema.prisma)

```prisma
model role {
  id          Int           @id @default(autoincrement())
  name        String          @unique
  description String?
  permissions role_permission[]
}

model permission {
  id       Int    @id @default(autoincrement())
  resource String   # Module name
  action   String   # Action type
  scope    String?  # Optional scope
}

model user_role {
  userId         Int
  roleId         Int
  organizationId Int?  # Optional scope
  departmentId   Int?  # Optional scope
}
```

## 2. Permission Codes

Format: `"resource_action"`

Examples:
- `vendor-invoices_view`
- `vendor-invoices_create`
- `invoices_edit_invoice`
- `roles_delete`

Available modules and actions are defined in `lib/rbac/data.ts` → `PERMISSION_MAP`.

## 3. Hooks

### useRBAC()

Check permissions in React components:

```tsx
import { useRBAC } from "@/components/providers/RBACProvider";

function MyComponent() {
  const { hasPermission, hasAuthorized } = useRBAC();
  
  // Check if user can view vendor invoices
  const canView = hasPermission("vendor-invoices", "view");
  
  // Check if user can access a URL
  const canAccess = hasAuthorized("/vendor-invoice-listing");
  
  return <div>{canView ? "Visible" : "Hidden"}</div>;
}
```

### usePermissions()

Alternative hook with more helpers:

```tsx
import { usePermissions } from "@/components/hooks/usePermissions";

function MyComponent() {
  const { hasPermission, canAccessModule, getModulePermissions } = usePermissions();
  
  if (hasPermission("invoices", "edit_invoice")) {
    // Show edit button
  }
  
  // Get all actions for a module
  const actions = getModulePermissions("roles"); // ["view", "create", "edit", "delete"]
}
```

## 4. Components

### RequirePermission

Hide UI elements based on permissions:

```tsx
import { RequirePermission } from "@/components/rbac/RequirePermission";

// Show only if user has permission
<RequirePermission module="vendor-invoices" action="create">
  <button>Create Invoice</button>
</RequirePermission>

// Default action is "view"
<RequirePermission module="reports">
  <Link to="/reports">Reports</Link>
</RequirePermission>

// With fallback
<RequirePermission module="roles" action="delete" fallback={<span>No access</span>}>
  <button>Delete Role</button>
</RequirePermission>
```

## 5. API Authorization

Protect API routes:

```ts
// app/api/invoices/route.ts
import { authorizeApiRequest, forbiddenResponse } from "@/lib/rbac/api-auth";

export async function GET(request: NextRequest) {
  const { success, user, error } = await authorizeApiRequest(request, {
    requirePermission: { module: "vendor-invoices", action: "view" }
  });
  
  if (!success) {
    return error.includes("Insufficient") 
      ? forbiddenResponse(error)
      : unauthorizedResponse(error);
  }
  
  // User has permission, proceed
}
```

## 6. Server Actions

Check permissions in server actions:

```ts
import { getCurrentUser } from "@/app/actions/session";
import { parsePermissionCodes, evaluatePermission } from "@/lib/rbac/data";

async function myAction() {
  const user = await getCurrentUser();
  if (!user) throw new Error("Not authenticated");
  
  const hasPerm = evaluatePermission(
    { permissions: parsePermissionCodes(user.permissions) } as any,
    "users",
    "add_modify_delete_users"
  );
  
  if (!hasPerm) throw new Error("Unauthorized");
}
```

## 7. Adding New Permissions

### Step 1: Add to PERMISSION_MAP

```ts
// lib/rbac/data.ts
export const PERMISSION_MAP: Record<RBACModule, { id: RBACAction; label: string }[]> = {
  // ...
  "my-module": [
    { id: "view", label: "View My Module" },
    { id: "create", label: "Create in My Module" },
    { id: "edit", label: "Edit My Module" },
  ],
};
```

### Step 2: Add Action Type

```ts
// lib/rbac/types.ts
export type RBACAction = 
  | "view"
  | "create"
  // ...
  | "custom_action"; // Add your action

export type RBACModule = 
  | "dashboard"
  // ...
  | "my-module"; // Add your module
```

### Step 3: Seed Database

Add to `lib/rbac/db-permissions.ts`:

```ts
export const NEW_PERMISSIONS = [
  // ...
  { id: 58, key: "view", label: "View My Module", resource: "my-module" },
  { id: 59, key: "create", label: "Create My Module", resource: "my-module" },
];

export const NEW_ROLE_PERMISSIONS = [
  // ...
  { role_id: 1, permission_id: 58 }, // Give to Master Edit role
];
```

Run: `npx tsx scripts/seed-rbac.ts` or call `seedRBACDataAdmin()` from admin panel.

## 8. Route Protection

Add new routes to `getRequiredPermissionForUrl` in `lib/rbac/data.ts`:

```ts
export function getRequiredPermissionForUrl(url: string) {
  if (url.startsWith("/my-new-page")) 
    return { module: "my-module", action: "view" };
  // ...
}
```

The `RBACProvider` automatically redirects unauthorized users to `/unauthorized`.

## 9. 5-Step Quick Start

1. **Define**: Add module/action to `PERMISSION_MAP` in `lib/rbac/data.ts`
2. **Seed**: Add permission to `NEW_PERMISSIONS` in `lib/rbac/db-permissions.ts`
3. **Assign**: Add `{ role_id, permission_id }` to `NEW_ROLE_PERMISSIONS`
4. **Protect**: Use `<RequirePermission>` in components or `authorizeApiRequest` in APIs
5. **Build**: Run seed script to update database

## File Locations

| File | Purpose |
|------|---------|
| `prisma/schema.prisma` | Database schema |
| `lib/rbac/types.ts` | TypeScript types |
| `lib/rbac/data.ts` | Permission map, route guards |
| `lib/rbac/db-permissions.ts` | Database seeding functions |
| `lib/rbac/api-auth.ts` | API middleware helpers |
| `components/rbac/RequirePermission.tsx` | React wrapper component |
| `components/hooks/usePermissions.ts` | Permission hook |
| `components/providers/RBACProvider.tsx` | Context provider |
| `app/actions/rbac/rbac-admin.ts` | Admin server actions |
