# niskan-web-skills Plugin Design

## Purpose

A Claude Code plugin that teaches AI agents how to set up new projects from niskan516's template ecosystem — replacing traditional CLI scaffolding tools with agent-driven project setup.

## Plugin Structure

```
niskan-web-skills/
├── plugin.json
├── skills/
│   ├── new-project.md          # Router — picks the right template
│   ├── new-nextjs.md           # Next.js 15 (App Router, SSR)
│   ├── new-tanstack-spa.md     # TanStack SPA (Vite, client-only)
│   ├── new-elysiajs.md         # ElysiaJS (backend API)
│   ├── new-tauri.md            # Tauri v2 (desktop app)
│   └── new-expo.md             # Expo SDK 54 (mobile, coming soon)
└── README.md
```

## Template Sources

| Template | GitHub Repo | Notes |
|----------|-------------|-------|
| Next.js | `niskan516/web-template` (subfolder `nextjs/`) | SSR web apps |
| TanStack SPA | `niskan516/web-template` (subfolder `tanstack-spa/`) | Client SPAs |
| ElysiaJS | `niskan516/web-template` (subfolder `elysiajs/`) | Backend APIs |
| Tauri | `niskan516/tauri-template` | Desktop apps |
| Expo | `niskan516/expo-template` | Mobile apps (not yet published) |

## Router Skill (`new-project.md`)

Decision criteria presented to user:

- **SSR web app / SEO site** → Next.js
- **Client SPA / dashboard** → TanStack SPA
- **Backend API** → ElysiaJS
- **Desktop app** → Tauri
- **Mobile app** → Expo
- **Full-stack web** → ElysiaJS + Next.js or TanStack SPA

Asks for: project name, target directory. Then invokes the specific template skill.

## Shared Setup Flow

Every template skill follows this sequence:

1. Clone the template repo
2. Extract subfolder if web-template (nextjs, tanstack-spa, elysiajs)
3. Ask template-specific questions
4. Replace all placeholders
5. Remove template-specific files
6. Reset git: `rm -rf .git && git init && git add -A && git commit -m "Initial commit from template"`
7. Run `bun install`
8. Verify with `bun run check:all` or equivalent

## Web-Template Clone Strategy

Since nextjs/tanstack-spa/elysiajs live in a monorepo:

1. Clone `niskan516/web-template` to a temp directory
2. Copy the chosen subfolder to target directory
3. Copy shared root config files (`.gitignore`, etc.) if present at root
4. Discard the rest

## Per-Template Customization Points

### Next.js

Questions: project name, app description.

| File | Find | Replace with |
|------|------|-------------|
| `package.json` | `nextjs-template` | project name |
| `app/manifest.json` | `Next.js Template` | app name |
| `app/manifest.json` | `Next.js App` | short name |
| `app/manifest.json` | `A modern Next.js SSR template with PWA support` | description |

### TanStack SPA

Questions: project name, app description.

| File | Find | Replace with |
|------|------|-------------|
| `package.json` | `tanstack-spa-template` | project name |
| `public/manifest.json` | `TanStack SPA Template` | app name |
| `public/manifest.json` | `TanStack SPA` | short name |
| `public/manifest.json` | `A modern React SPA with TanStack Router and PWA support` | description |

### ElysiaJS

Questions: project name.

| File | Find | Replace with |
|------|------|-------------|
| `package.json` | `elysiajs-template` | project name |

### Tauri

Questions: project name, app description, author/publisher, bundle identifier (`com.username.app-name`), security email, GitHub username/repo.

| File | Find | Replace with |
|------|------|-------------|
| `package.json` | `tauri-app-template` | project name |
| `index.html` | `<title>Tauri + React + Typescript</title>` | app title |
| `src-tauri/tauri.conf.json` | `tauri-app` (productName) | app name |
| `src-tauri/tauri.conf.json` | `com.tauri-app.app` | bundle identifier |
| `src-tauri/tauri.conf.json` | `tauri-app` (window title) | app name |
| `src-tauri/tauri.conf.json` | `Your Name` | publisher name |
| `src-tauri/tauri.conf.json` | `A Tauri React template application` | short description |
| `src-tauri/tauri.conf.json` | `A modern Tauri React template...` | long description |
| `src-tauri/tauri.conf.json` | `Copyright © 2025 Your Name...` | copyright |
| `src-tauri/tauri.conf.json` | updater endpoint URL | user's GitHub repo URL |
| `src-tauri/Cargo.toml` | `tauri-app` | crate name (snake_case) |
| `src-tauri/Cargo.toml` | `A Tauri App` | description |
| `src-tauri/Cargo.toml` | `["you"]` | author |
| `docs/SECURITY.md` | `YOUR_SECURITY_EMAIL` | email |
| `docs/CONTRIBUTING.md` | repo URL placeholders | user's repo |
| `.github/workflows/release.yml` | `Tauri Template App` | app name |

Post-setup: Remind user to run `tauri signer generate` and set GitHub secrets (`TAURI_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`).

Files to delete: `docs/USING_THIS_TEMPLATE.md`

### Expo

Questions: app name, app slug, URL scheme, bundle ID, EAS project ID, Expo owner, Apple Team ID, ASC App ID.

Primary approach: Run `bun run setup` which handles all replacements.

Fallback manual replacements:

| File | Placeholder | Replace with |
|------|-------------|-------------|
| `app.config.ts` | `expo-template` (name) | app name |
| `app.config.ts` | `expo-template` (slug) | app slug |
| `app.config.ts` | `expotemplate` (scheme) | URL scheme |
| `app.config.ts` | `com.example.expotemplate` | bundle ID |
| `app.config.ts` | `__EAS_PROJECT_ID__` | EAS project ID |
| `app.config.ts` | `__EXPO_OWNER__` | Expo owner |
| `eas.json` | `__ASC_APP_ID__` | App Store Connect ID |
| `eas.json` | `__APPLE_TEAM_ID__` | Apple Team ID |
| `package.json` | `expo-template` | project name |
| `.github/workflows/*.yml` | `__EXPO_OWNER__` and `expo-template` | owner and slug |

Post-setup: Set `EXPO_TOKEN` in GitHub Secrets for CI/CD.

## Skill Trigger Keywords

| Skill | Triggers |
|-------|----------|
| `new-project` | "new project", "set up project", "create app", "scaffold", "init" |
| `new-nextjs` | "next.js", "nextjs", "SSR", "server-rendered" |
| `new-tanstack-spa` | "tanstack", "SPA", "single page app", "vite react", "dashboard" |
| `new-elysiajs` | "elysia", "backend", "API server", "REST API" |
| `new-tauri` | "tauri", "desktop app", "native app" |
| `new-expo` | "expo", "react native", "mobile app", "iOS", "android" |

## Distribution

- **Claude Code plugin**: Install via plugin system with `plugin.json`
- **Standalone**: Reference individual skill markdown files directly
