---
trigger: always_on
---

# 🛡️ Next.js + shadcn/ui Best Practices & Project Flow

This document outlines the standard coding practices, folder structure, and common workflows for this project.

---

## 📂 Folder Structure (src/)

We follow a modular, scalable folder structure designed for Next.js App Router projects.

```text
src/
├── app/                # Route Handlers, Layouts, and Pages
│   ├── (auth)/         # Auth-related routes (grouped)
│   ├── (dashboard)/    # Dashboard-related routes (grouped)
│   ├── api/            # API Route Handlers
│   ├── layout.js       # Root layout
│   └── page.js         # Homepage
├── components/         # React Components
│   ├── ui/             # shadcn/ui base components (strictly for raw UI)
│   ├── shared/         # Reusable components used across multiple features
│   └── features/       # Feature-specific components (e.g., dashboard, auth)
├── hooks/              # Custom React hooks
├── lib/                # Utility functions, clients (Prisma, Supabase, etc.)
│   └── utils.js        # CN utility and shared helpers
├── providers/          # Context Providers (Theme, QueryClient, Auth)
├── services/           # Data fetching logic and API wrappers
├── store/              # State management (Zustand, Jotai, etc.)
├── types/              # (Optional for JS) JSDoc or type definitions
└── constants/          # Static config, menu items, enum values
```

---

## 🚀 Next.js Best Practices

### 1. Server vs. Client Components
- **Default to Server Components**: Use RSC by default for better performance and smaller bundle size.
- **Use Client Components (`'use client'`) only when**:
  - Using hooks (`useState`, `useEffect`, `useContext`)
  - Using browser APIs (localStorage, etc.)
  - Handling interactivity (buttons, forms, click handlers)
- **Leaf Components (Client)**: Keep Client Components as small as possible at the "leaf" of the component tree.

### 2. Data Fetching
- **Server-Side Fetching**: Fetch data directly in Server Components using `async/await`.
- **Error Boundaries**: Use `error.js` for granular error handling.
- **Loading UI**: Use `loading.js` for instant feedback via React Suspense.
- **Caching**: Leverage Next.js built-in `fetch` cache and `revalidateTag` / `revalidatePath`.

### 3. SEO & Metadata
- **Static Metadata**: Export `metadata` object from pages.
- **Dynamic Metadata**: Use `generateMetadata` for dynamic routes.
- **Semantic HTML**: Use proper tags (`<header>`, `<main>`, `<section>`, `<h1>`-`<h6>`).

---

## 🎨 shadcn/ui & Styling

### 1. Component Usage
- **Don't modify the source directly**: Unless absolutely necessary, keep `components/ui` as clean as possible.
- **Composition**: Wrap `ui` components in feature-specific components to add logic or specific variants.
- **Utility Classes**: Use `cn()` from `lib/utils` for conditional classes.

### 2. Tailwind CSS (v4) Best Practices
- **Variables**: Use CSS variables for theme-specific colors.
- **Consistency**: Stick to existing design tokens for padding, margin, and colors.
- **Responsiveness**: Always build with a **mobile-first** approach.

---

## 🛠️ General Workflow

### 1. Adding a New Route
1. Create a directory in `src/app`.
2. Add `page.js` for the main view.
3. Add `layout.js` if a sub-layout is needed.
4. Add `loading.js` for skeleton screens.

### 2. Adding a New UI Component
1. Run `npx shadcn@latest add <component-name>`.
2. Verify it appears in `src/components/ui`.
3. If it needs custom logic, create a wrapper in `src/components/shared` or `src/components/features`.

### 3. State Management
- **URL for State**: Use search params for shareable filters/sorting.
- **Zustand**: Use for global UI state (modals, auth state).
- **React Query**: Use for client-side data fetching and synchronization (if not using Server Actions).

---

## 📝 Code Quality
- **Naming**: 
  - Components: `PascalCase`
  - Functions/Variables: `camelCase`
  - Files: `kebab-case` (except for component files which can be PascalCase if preferred).
- **JS Documentation**: Use JSDoc for complex functions to improve IDE intellisense.
