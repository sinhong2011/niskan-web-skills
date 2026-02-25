# niskan-web-skills

A Claude Code plugin that teaches AI agents how to scaffold new projects from niskan516's template ecosystem — replacing traditional CLI scaffolding tools with agent-driven project setup.

## Installation

```bash
claude plugin marketplace add sinhong2011/niskan-web-skills
claude plugin install niskan-web-skills
```

## Skills

| Skill | Trigger Phrases | Template Source |
|-------|----------------|----------------|
| `new-project` | "create a new project", "scaffold an app", "init a project" | Routes to the right template |
| `new-nextjs` | "next.js", "nextjs", "SSR", "server-rendered" | [`niskan516/web-template`](https://github.com/niskan516/web-template) → `nextjs/` |
| `new-tanstack-spa` | "tanstack", "SPA", "single page app", "dashboard" | [`niskan516/web-template`](https://github.com/niskan516/web-template) → `tanstack-spa/` |
| `new-elysiajs` | "elysia", "backend", "API server", "REST API" | [`niskan516/web-template`](https://github.com/niskan516/web-template) → `elysiajs/` |
| `new-tauri` | "tauri", "desktop app", "native app" | [`niskan516/tauri-template`](https://github.com/niskan516/tauri-template) |
| `new-expo` | "expo", "react native", "mobile app" | `niskan516/expo-template` (coming soon) |

## Usage

Just tell Claude what you want to build:

```
> Create a new Next.js app called my-web-app
> Scaffold a TanStack SPA for a dashboard
> Set up a new Tauri desktop app
> I need a backend API with ElysiaJS
```

The `new-project` router skill activates automatically to help pick the right template. Each template skill handles the full lifecycle: clone, customize, git init, install dependencies, and verify.

## Tech Stacks

### Next.js
Next.js 15 (App Router), React 19, Tailwind CSS v4, shadcn, Zustand v5, TanStack Query v5, Lingui v5, Serwist PWA, Biome, Lefthook, Vitest + Playwright

### TanStack SPA
React 19, TanStack Router v1, Vite 7, Tailwind CSS v4, shadcn, Zustand v5, TanStack Query v5, Lingui v5, Serwist PWA, Biome, Lefthook, Vitest + Playwright

### ElysiaJS
ElysiaJS, Bun, Drizzle ORM, PostgreSQL, better-auth, Eden type export, TypeBox validation, Swagger, LogTape, Biome, Lefthook, Vitest

### Tauri
Tauri v2, Rust, React 19, TanStack Router v1, Vite 7, Tailwind CSS v4, shadcn, Zustand v5, TanStack Query v5, Lingui v5, tauri-specta, Biome, Lefthook, Vitest + Playwright

### Expo
Expo SDK 54, React 19, React Native 0.81, Expo Router 6, Zustand 5, TanStack Query 5, Unistyles 3, MMKV, ky, Zod 4, Lingui 5, Biome 2, Jest 29, EAS Build

## Prerequisites

- [Bun](https://bun.sh/) — package manager and runtime
- [Git](https://git-scm.com/)
- [Rust](https://rustup.rs/) — for Tauri templates only

## License

MIT
