# ADR-001: Frontend Framework Selection (Next.js / React / TypeScript / Tailwind CSS)

## Status
**Accepted**

## Context
LifeOS requires a modern, responsive, and performant web frontend designed for non-technical users. The frontend must support rich interactive dashboards, dynamic form validations, robust component reusability, strong type safety, and optimal initial page load performance.

## Decision
We will build the LifeOS frontend using **Next.js** (App Router) with **React**, **TypeScript**, and **Tailwind CSS**.

- **Next.js**: Provides hybrid rendering (Server-Side Rendering and Client Components), file-system routing, and built-in performance optimizations.
- **React**: Industry standard UI library with a mature ecosystem of accessible component primitives.
- **TypeScript**: Guarantees compile-time type safety, minimizing runtime errors across API response mappings.
- **Tailwind CSS**: Utility-first CSS framework providing rapid UI development, consistent design tokens, and small production bundle sizes.

## Alternatives Considered
- **Vite + React SPA**: Simpler setup, but lacks native server-side rendering, built-in SEO capabilities, and integrated server route handlers for future edge features.
- **Vue.js / Nuxt**: Good developer experience, but smaller component ecosystem for complex dashboard data visualizations compared to React.
- **Svelte / SvelteKit**: Fast performance, but less ubiquitous community libraries for enterprise forms and accessibility testing.

## Consequences
### Positive
- High developer productivity with React component ecosystem.
- Type safety shared across UI states and API client models.
- Excellent responsive design velocity with Tailwind CSS.
- Fast initial page loads using Server-Side Rendering (SSR).

### Negative / Trade-offs
- Next.js App Router has a minor learning curve regarding server vs. client components (`use client`).
- Node.js runtime required for server-side rendering in production environments.
