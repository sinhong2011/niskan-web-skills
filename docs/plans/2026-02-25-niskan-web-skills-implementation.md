# niskan-web-skills Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create a Claude Code plugin with skills that teach AI agents how to clone and customize niskan516's project templates.

**Architecture:** Flat plugin with 6 self-contained skills — one router skill (`new-project`) and five template-specific skills. Each skill is a complete playbook: clone, ask questions, replace placeholders, clean up, verify.

**Tech Stack:** Claude Code plugin (`.claude-plugin/plugin.json`), Markdown skills (`SKILL.md`)

---

### Task 1: Create plugin manifest

**Files:**
- Create: `.claude-plugin/plugin.json`

**Step 1: Create directory**

```bash
mkdir -p .claude-plugin
```

**Step 2: Write plugin.json**

```json
{
  "name": "niskan-web-skills",
  "version": "1.0.0",
  "description": "AI agent skills for scaffolding new projects from niskan516 templates",
  "author": {
    "name": "niskan516"
  },
  "repository": "https://github.com/niskan516/niskan-web-skills",
  "license": "MIT",
  "keywords": ["template", "scaffolding", "nextjs", "tanstack", "elysiajs", "tauri", "expo"]
}
```

**Step 3: Commit**

```bash
git add .claude-plugin/plugin.json
git commit -m "feat: add plugin manifest"
```

---

### Task 2: Create router skill (`new-project`)

**Files:**
- Create: `skills/new-project/SKILL.md`

**Step 1: Create directory**

```bash
mkdir -p skills/new-project
```

**Step 2: Write SKILL.md**

The router skill should:
- Trigger on: "new project", "set up project", "create app", "scaffold", "init", "start a new"
- Present decision criteria to help pick the right template
- Ask for project name and target directory
- Hand off to the specific template skill by name

Content guidance:
- Frontmatter: third-person description with trigger phrases
- Body: imperative form, ~500 words (simple routing logic)
- Decision table mapping use cases to template skills
- Shared setup overview (what every template does: clone, customize, git init, bun install, verify)

**Step 3: Commit**

```bash
git add skills/new-project/SKILL.md
git commit -m "feat: add new-project router skill"
```

---

### Task 3: Create Next.js skill (`new-nextjs`)

**Files:**
- Create: `skills/new-nextjs/SKILL.md`

**Step 1: Create directory**

```bash
mkdir -p skills/new-nextjs
```

**Step 2: Write SKILL.md**

Trigger phrases: "next.js", "nextjs", "SSR", "server-rendered", "new next app"

Clone source: `niskan516/web-template` → extract `nextjs/` subfolder

Questions to ask user:
- Project name (kebab-case, used in package.json)
- App description (used in PWA manifest)

Customization steps (exact find/replace):
1. `package.json`: replace `nextjs-template` with project name
2. `app/manifest.json`: replace `Next.js Template` with app name
3. `app/manifest.json`: replace `Next.js App` with short name
4. `app/manifest.json`: replace `A modern Next.js SSR template with PWA support` with description

Clone strategy for web-template subfolder:
1. Clone `niskan516/web-template` into temp dir
2. Copy `nextjs/` contents to target directory
3. Copy shared root configs if present (`.gitignore`, root `biome.json`, etc.)
4. Remove temp dir

Post-customize steps:
1. Remove template-only files if any exist
2. `rm -rf .git && git init`
3. `bun install`
4. `git add -A && git commit -m "Initial commit from nextjs template"`
5. `bun run check:all` to verify

Include tech stack summary so agent understands what was set up:
- Next.js 15 (App Router), React 19, Tailwind CSS v4, shadcn, Zustand v5, TanStack Query v5, Lingui v5, Serwist PWA, Biome, Lefthook, Vitest + Playwright

**Step 3: Commit**

```bash
git add skills/new-nextjs/SKILL.md
git commit -m "feat: add new-nextjs template skill"
```

---

### Task 4: Create TanStack SPA skill (`new-tanstack-spa`)

**Files:**
- Create: `skills/new-tanstack-spa/SKILL.md`

**Step 1: Create directory**

```bash
mkdir -p skills/new-tanstack-spa
```

**Step 2: Write SKILL.md**

Trigger phrases: "tanstack", "SPA", "single page app", "vite react", "dashboard", "client app"

Clone source: `niskan516/web-template` → extract `tanstack-spa/` subfolder

Questions to ask user:
- Project name
- App description

Customization steps:
1. `package.json`: replace `tanstack-spa-template` with project name
2. `public/manifest.json`: replace `TanStack SPA Template` with app name
3. `public/manifest.json`: replace `TanStack SPA` with short name
4. `public/manifest.json`: replace `A modern React SPA with TanStack Router and PWA support` with description

Same clone strategy and post-customize steps as Next.js skill.

Tech stack: React 19, TanStack Router v1, Vite 7, Tailwind CSS v4, shadcn, Zustand v5, TanStack Query v5, Lingui v5, Serwist PWA, Biome, Lefthook, Vitest + Playwright

**Step 3: Commit**

```bash
git add skills/new-tanstack-spa/SKILL.md
git commit -m "feat: add new-tanstack-spa template skill"
```

---

### Task 5: Create ElysiaJS skill (`new-elysiajs`)

**Files:**
- Create: `skills/new-elysiajs/SKILL.md`

**Step 1: Create directory**

```bash
mkdir -p skills/new-elysiajs
```

**Step 2: Write SKILL.md**

Trigger phrases: "elysia", "elysiajs", "backend", "API server", "REST API", "backend API"

Clone source: `niskan516/web-template` → extract `elysiajs/` subfolder

Questions to ask user:
- Project name

Customization steps:
1. `package.json`: replace `elysiajs-template` with project name

Same clone strategy and post-customize steps as Next.js skill.

Tech stack: ElysiaJS, Bun, Drizzle ORM, PostgreSQL, better-auth, Eden type export, TypeBox validation, Swagger, LogTape, Biome, Lefthook, Vitest

**Step 3: Commit**

```bash
git add skills/new-elysiajs/SKILL.md
git commit -m "feat: add new-elysiajs template skill"
```

---

### Task 6: Create Tauri skill (`new-tauri`)

**Files:**
- Create: `skills/new-tauri/SKILL.md`

**Step 1: Create directory**

```bash
mkdir -p skills/new-tauri
```

**Step 2: Write SKILL.md**

Trigger phrases: "tauri", "desktop app", "native app", "desktop application", "cross-platform desktop"

Clone source: `niskan516/tauri-template` (full repo clone)

Questions to ask user:
- Project name (kebab-case)
- App description (short + long)
- Author/publisher name
- Bundle identifier (e.g., `com.niskan.my-app`)
- GitHub username and repo name
- Security contact email

Customization steps (14+ replacements):
1. `package.json`: `tauri-app-template` → project name
2. `index.html`: `<title>Tauri + React + Typescript</title>` → app title
3. `src-tauri/tauri.conf.json`: `tauri-app` (productName) → app name
4. `src-tauri/tauri.conf.json`: `com.tauri-app.app` → bundle identifier
5. `src-tauri/tauri.conf.json`: `tauri-app` (window title) → app name
6. `src-tauri/tauri.conf.json`: `Your Name` → publisher name
7. `src-tauri/tauri.conf.json`: `A Tauri React template application` → short description
8. `src-tauri/tauri.conf.json`: `A modern Tauri React template...` → long description
9. `src-tauri/tauri.conf.json`: `Copyright © 2025 Your Name...` → copyright
10. `src-tauri/tauri.conf.json`: updater endpoint URL → user's repo releases URL
11. `src-tauri/Cargo.toml`: `tauri-app` → crate name (snake_case)
12. `src-tauri/Cargo.toml`: `A Tauri App` → description
13. `src-tauri/Cargo.toml`: `["you"]` → author
14. `docs/SECURITY.md`: `YOUR_SECURITY_EMAIL` → email
15. `docs/CONTRIBUTING.md`: repo URL placeholders → user's repo
16. `.github/workflows/release.yml`: `Tauri Template App` → app name

Files to delete: `docs/USING_THIS_TEMPLATE.md`

Post-setup reminders:
- Run `tauri signer generate -w ~/.tauri/<app-name>.key` for signing keys
- Set GitHub secrets: `TAURI_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`

Post-customize steps:
1. Delete `docs/USING_THIS_TEMPLATE.md`
2. `rm -rf .git && git init`
3. `bun install`
4. `git add -A && git commit -m "Initial commit from tauri template"`
5. `bun run check:all` to verify

Tech stack: Tauri v2, Rust, React 19, TanStack Router v1, Vite 7, Tailwind CSS v4, shadcn, Zustand v5, TanStack Query v5, Lingui v5, Biome, Lefthook, Vitest + Playwright, tauri-specta

**Step 3: Commit**

```bash
git add skills/new-tauri/SKILL.md
git commit -m "feat: add new-tauri template skill"
```

---

### Task 7: Create Expo skill (`new-expo`)

**Files:**
- Create: `skills/new-expo/SKILL.md`

**Step 1: Create directory**

```bash
mkdir -p skills/new-expo
```

**Step 2: Write SKILL.md**

Trigger phrases: "expo", "react native", "mobile app", "iOS app", "android app", "mobile"

Clone source: `niskan516/expo-template` (full repo clone) — **mark as coming soon, repo not yet published**

Questions to ask user:
- App name (display name)
- App slug (URL-safe identifier)
- URL scheme (no hyphens, for deep linking)
- Bundle ID (e.g., `com.example.myapp`)
- EAS project ID
- Expo owner username
- Apple Team ID
- App Store Connect ID

Primary approach: Run `bun run setup` which handles all replacements interactively.

Fallback manual customization steps:
1. `app.config.ts`: `expo-template` (name) → app name
2. `app.config.ts`: `expo-template` (slug) → app slug
3. `app.config.ts`: `expotemplate` (scheme) → URL scheme
4. `app.config.ts`: `com.example.expotemplate` → bundle ID
5. `app.config.ts`: `__EAS_PROJECT_ID__` → EAS project ID
6. `app.config.ts`: `__EXPO_OWNER__` → Expo owner
7. `eas.json`: `__ASC_APP_ID__` → App Store Connect ID
8. `eas.json`: `__APPLE_TEAM_ID__` → Apple Team ID
9. `package.json`: `expo-template` → project name
10. `.github/workflows/*.yml`: `__EXPO_OWNER__` and `expo-template` → owner and slug

Post-setup reminders:
- Set `EXPO_TOKEN` in GitHub Secrets for CI/CD
- Run `eas build:configure` if not already configured

Post-customize steps:
1. `rm -rf .git && git init`
2. `bun install`
3. `git add -A && git commit -m "Initial commit from expo template"`
4. `bun run start` to verify

Tech stack: Expo SDK 54, React 19, React Native 0.81, Expo Router 6, Zustand 5, TanStack Query 5, Unistyles 3, MMKV, ky, Zod 4, Lingui 5, Biome 2, Jest 29, EAS Build

**Step 3: Commit**

```bash
git add skills/new-expo/SKILL.md
git commit -m "feat: add new-expo template skill (coming soon)"
```

---

### Task 8: Verify plugin structure

**Step 1: Check plugin loads correctly**

Verify the final directory structure matches:

```
niskan-web-skills/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── new-project/
│   │   └── SKILL.md
│   ├── new-nextjs/
│   │   └── SKILL.md
│   ├── new-tanstack-spa/
│   │   └── SKILL.md
│   ├── new-elysiajs/
│   │   └── SKILL.md
│   ├── new-tauri/
│   │   └── SKILL.md
│   └── new-expo/
│       └── SKILL.md
└── docs/
    └── plans/
        └── ...
```

**Step 2: Validate each SKILL.md**

For each skill, verify:
- Has YAML frontmatter with `name` and `description`
- Description uses third person ("This skill should be used when...")
- Description includes specific trigger phrases
- Body uses imperative form (no "you should")
- Body is under 2,000 words

**Step 3: Commit**

```bash
git add -A
git commit -m "chore: verify plugin structure"
```
