---
name: react-fsd-lite
description: >-
  Use when designing, implementing, refactoring, or reviewing a React frontend
  with FSD-lite in a Vite SPA or a Next.js App Router app. Covers numbered layers,
  slice imports, routing, component and CSS reuse, hooks, pure TypeScript functions,
  and React Compiler conventions. Apply to PRs that mix screen markup with domain
  rules, duplicate UI behavior or styles, or put code in the wrong slice.
---

# React FSD-lite

Identify the application that owns the change. Check its package manifest, router entry, aliases, build configuration, and one nearby screen. In a monorepo, select the reference for the affected app:

- [Vite SPA](references/vite-spa.md) for React Router or TanStack Router.
- [Next.js App Router](references/next-app-router.md) for route files and Server/Client Component boundaries.

## Place code with its owner

Use these physical folder names when establishing the layout. Create a layer when it has a responsibility. Keep existing aliases working and limit moves to the requested change.

| Layer | What it owns |
| --- | --- |
| `00_app` | Application bootstrap, providers, global styles, router setup |
| `10_pages` | A screen, its layout, page-specific reads and user interactions |
| `20_widgets` | A self-contained section reused across screens, or an independently meaningful block of a larger page |
| `30_features` | A user action with its own workflow, such as rescheduling an appointment from several screens |
| `40_entities` | A reusable domain concept, its rules, data representation, or compact UI |
| `50_shared` | Domain-free building blocks such as buttons, tokens, date utilities, and the HTTP client |

Start a screen-specific change in its page. If a second caller appears, compare what changes together. A reusable cancellation policy belongs with the entity. The dialog that confirms cancellation and refreshes affected views can belong to the feature. A generic dialog primitive belongs in Shared.

- Import across layers toward lower layers. Keep distinct slices on the same layer independent. Compose them in a higher layer. Reserve a documented consumer-specific `@x` entry for an unavoidable relationship between entities.
- Import other slices through their public entry, usually `index.ts`. Within a slice, use relative imports to concrete files. App and Shared contain segments that can reference one another within their layer.
- Put markup, local interaction state, and component styles in `ui/`. Put state, validation, and domain decisions in `model/`. Keep the request, wire format, and response decoder together in `api/`. Use `lib/` for a slice-local helper with a clear purpose. Add segments as needed. Prefer named exports and PascalCase filenames for hand-written UI components, subject to framework entry conventions.

## Review React and TypeScript together

1. **Trace the behavior.** Follow an event or data change from the screen to the rule and its consumers. A local disclosure can own its open state. A rule that depends only on inputs can be a pure function, even if first used in one screen. Extract a hook for cohesive React work such as a subscription and its cleanup. Components that must stay in sync need a common state owner.
2. **Check state and effects.** Derive display values from current props and state during rendering. Submit an action through the existing event or form flow. Keep effects that synchronize an external system. Reuse the project's loader or query cache as the source of remote data.
3. **Inspect component contracts.** Search for an existing primitive and compare its behavior at real call sites, including keyboard focus and disabled states. If only content varies, compose with `children` or a named slot. Keep screen-specific handlers with the caller. For new callbacks, follow the project's naming pattern, such as an `onSave` prop and a local `handleSave`.
4. **Read styles beside their markup.** The component owns its variants and states. Its parent owns layout and spacing between children. Flag a copied selector or hard-coded value when an existing component variant or token already serves the same role. Equal pixel values alone do not justify a new token. Use the project's CSS approach, including colocated CSS Modules where adopted.
5. **Check data at entry.** Trace an unchecked assertion or `any` to a value that could break the UI. Parse untrusted data once at the owning boundary with an existing decoder or type guard. If the type allows an impossible UI state, express the valid alternatives with a discriminated union.

## React Compiler

Check the app's build configuration. In projects using React Compiler, do not introduce `useMemo`, `useCallback`, or `React.memo` (including the named `memo` import), or request them in review. If profiling identifies a bottleneck, check compiler coverage for the affected component. Keep existing memoization unless removal has a specific justification and a test. In projects without the compiler, consider manual memoization when measurements show costly recalculation or a known consumer benefits from stable identity.

## Deliver the review or change

For review-only requests, report findings in impact order. Give the location, the affected behavior or maintenance cost, and the smallest change that addresses it. For duplication, cite both implementations. Skip findings supported only by file length, prop count, or visual preference.

When implementing, trace affected callers and public exports. Run the project's relevant checks and verify the interaction that changed, including form submission, request timing, or cache refresh when applicable.
