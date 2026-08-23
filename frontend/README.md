# LifeOS — Frontend Service

## Overview
The LifeOS frontend is a modern web application built with **Next.js** (App Router), **React**, **TypeScript**, and **Tailwind CSS**.

## Status
- **Phase**: MVP Scaffolding
- **Status**: [Planned / Ready for Implementation]

## Architecture & Standards
- Read the architecture documentation in [`../docs/03-architecture/architecture.md`](../docs/03-architecture/architecture.md)
- Follow the frontend standards in [`../docs/09-engineering/coding-standards.md`](../docs/09-engineering/coding-standards.md)
- ADR Reference: [`../docs/03-architecture/decisions/ADR-001-frontend-framework.md`](../docs/03-architecture/decisions/ADR-001-frontend-framework.md)

## Planned Directory Structure
```text
frontend/
├── app/                  # Next.js App Router pages and layouts
│   ├── (auth)/           # Login, Register pages
│   ├── (dashboard)/      # Dashboard, Bills, Expenses, Reminders
│   ├── layout.tsx
│   └── page.tsx
├── components/           # Reusable UI components (buttons, modals, tables, cards)
├── lib/                  # Utility functions, API clients, auth helpers
├── hooks/                # Custom React hooks
├── types/                # TypeScript interface and type declarations
├── styles/               # Global CSS and Tailwind configurations
├── public/               # Static assets (icons, images)
├── package.json
└── tsconfig.json
```
