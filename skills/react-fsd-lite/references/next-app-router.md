# Next.js App Router

## Route entries and page slices

Keep Next.js file conventions such as `page.tsx`, `layout.tsx`, and `route.ts` in `src/app/`. Place FSD layers under `src/layers/`. Use `00_app` for application-wide providers and setup, and the ordinary FSD layers `10_pages` through `50_shared` for frontend code.

For an orders screen, let the route entry reach the page through the slice's public API. In this example `@pages/*` maps to `src/layers/10_pages/*`. Use the project's equivalent alias when available.

```tsx
// src/app/orders/page.tsx
export { OrdersPage as default } from '@pages/orders';
```

```ts
// src/layers/10_pages/orders/index.ts
export { OrdersPage } from './ui/OrdersPage';
```

Default new route-facing pages to a named async Server Component such as `OrdersPage` in `OrdersPage.tsx`. Let it read route inputs, load initial data, and compose the screen. Keep existing synchronous Server Components when they already meet their callers' needs.

## Server and client boundaries

- Put `'use client'` on the nearest component that needs event handlers, browser APIs, or local state. A filter or dialog used only on this page can live in its `ui/` directory.
- Trace what the client imports. In the example above, the slice root exports a server page. Inside that slice, import a pure formatter directly by relative path. Give external consumers a client-safe public entry when they need one.
- A page can pass server-rendered content into a client panel as `children`. That content can be fetched while the panel is closed. If a report must load on first expansion, keep the request attached to opening the panel.

## Forms and data refresh

- Keep submissions on the existing `<form action={save}>` or submit button's `formAction`. Preserve keyboard submission and any requirement to submit before hydration.
- In a Server Action, authorize the caller and validate the input before writing. For a form submission, read the named fields from `FormData`. Reserve a Route Handler for an HTTP contract, such as an external callback.
- After a mutation, refresh the affected route, tag, or client query cache only when it holds a result that changed. A server-rendered read for a static display needs no additional client cache.
