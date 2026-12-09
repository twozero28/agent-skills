# Vite SPA

Place the numbered layers directly under `src/`. When the app owns `src/main.tsx`, keep it focused on mounting the app. Put global providers and router setup in `src/00_app/`. Preserve framework-managed entry points.

## Connect a route to a screen

- Match the installed React Router mode. Keep JSX routes in Declarative Mode, route objects in Data Mode, and route modules in Framework Mode. Connect the route to the page slice through its public entry.
- For TanStack file routing, read the project's `routesDirectory` and `generatedRouteTree` settings. Let the router generate the route tree.
- Keep URL parameters, redirects, loading, and submission wiring with the route. Place screen markup in its page and domain rules in the slice that owns them.

For example, with TanStack Router's default route directory, `src/routes/reports.tsx` can expose the report screen:

```tsx
import { createFileRoute } from '@tanstack/react-router';
import { ReportsPage } from '@pages/reports';

export const Route = createFileRoute('/reports')({
  component: ReportsPage,
});
```

Here `@pages/reports` resolves to `src/10_pages/reports/index.ts`, which exports the screen from `ui/ReportsPage.tsx`. When using layer aliases, verify that TypeScript and Vite resolve the same paths.

## Own the request and its updates

- Keep a report-only request and its response decoder in `10_pages/reports/api/`. Reuse the project's HTTP client from `50_shared/api/` if it has one.
- When a route loader and screen need the same data, consume the loader result or share the existing query cache. Check for a duplicate request on mount.
- Preserve the submission path of a React Router form that already uses a route action. After a write, use the project's loader revalidation or cache update mechanism. If both list and detail screens display the changed value, verify both receive it.
