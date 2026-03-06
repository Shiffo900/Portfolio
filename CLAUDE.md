# CLAUDE.md — Portfolio Project

This file provides guidance for AI assistants (Claude and others) working in this repository. Update this file as the project evolves.

---

## Project Overview

**Repository:** Shiffo900/Portfolio
**Type:** Personal portfolio website
**Status:** Initial setup — no source files yet. This CLAUDE.md was created ahead of the first commit to establish conventions early.

When the tech stack is chosen and files are added, update the sections below accordingly.

---

## Repository State

> **Note:** This repository is currently empty (no source code, no dependencies, no config). The sections below are placeholders to be filled in once development begins. Remove this note when the project has substance.

---

## Tech Stack

_To be determined. Common choices for a portfolio site:_

| Concern | Likely options |
|---|---|
| Framework | Next.js, Astro, SvelteKit, plain HTML/CSS |
| Styling | Tailwind CSS, CSS Modules, Sass |
| Language | TypeScript (preferred) or JavaScript |
| Package manager | npm, pnpm, or yarn |
| Deployment | Vercel, Netlify, GitHub Pages |

**Update this table once the stack is decided.**

---

## Directory Structure

_To be filled in once the project scaffold is created. Example structure for a Next.js portfolio:_

```
Portfolio/
├── CLAUDE.md              # This file
├── README.md              # Human-readable project description
├── package.json
├── tsconfig.json
├── next.config.ts         # (or vite.config.ts / astro.config.ts)
├── .env.example           # Template for environment variables (never commit .env)
├── public/                # Static assets (images, fonts, icons)
├── src/
│   ├── app/               # App router pages (Next.js) or routes
│   ├── components/        # Reusable UI components
│   ├── styles/            # Global styles or Tailwind config
│   ├── lib/               # Utility functions and helpers
│   └── data/              # Static content (projects, experience, etc.)
└── tests/                 # Test files mirroring src/ structure
```

---

## Development Workflow

### Getting started

```bash
# Install dependencies
npm install          # or: pnpm install / yarn install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview
```

### Branch strategy

- **Main branch:** `main` (production-ready)
- **Feature branches:** `feature/<short-description>`
- **Fix branches:** `fix/<short-description>`
- **AI branches:** `claude/<task-id>` (automatically created by Claude Code)

All AI-generated changes are developed on `claude/...` branches and must be reviewed before merging to `main`.

### Commits

Use conventional commits:

```
feat: add projects section with filtering
fix: correct mobile nav overflow on small screens
style: apply consistent spacing to hero section
refactor: extract ProjectCard into its own component
docs: update README with deployment steps
chore: update dependencies
```

---

## Key Conventions

### Code style

- **TypeScript** is preferred over plain JavaScript. Enable strict mode.
- Use named exports; avoid default exports for components (makes refactoring easier).
- Keep components small and focused — one responsibility per file.
- Co-locate styles with components when using CSS Modules.
- Prefer `const` over `let`; avoid `var`.

### Naming

| Thing | Convention | Example |
|---|---|---|
| Components | PascalCase | `ProjectCard.tsx` |
| Hooks | camelCase, `use` prefix | `useScrollPosition.ts` |
| Utilities | camelCase | `formatDate.ts` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_PROJECTS` |
| CSS classes (Tailwind) | utility-first, no custom names unless needed | — |

### File organization

- One component per file.
- Index files (`index.ts`) are acceptable for barrel exports from a directory, but avoid deep barrel chains.
- Test files live next to the source file: `Button.tsx` → `Button.test.tsx`.

---

## Environment Variables

- Never commit `.env` or any file containing real secrets.
- Always provide `.env.example` with placeholder values and comments.
- Prefix client-side variables appropriately (`NEXT_PUBLIC_`, `VITE_`, etc.) per the framework's requirements.

Example `.env.example`:

```bash
# Contact form (e.g. EmailJS or Resend)
NEXT_PUBLIC_EMAILJS_SERVICE_ID=your_service_id
EMAILJS_PRIVATE_KEY=your_private_key

# Analytics (optional)
NEXT_PUBLIC_GA_MEASUREMENT_ID=G-XXXXXXXXXX
```

---

## Testing

_Update this section once a test framework is added._

Preferred setup:
- **Unit/component tests:** Vitest + Testing Library
- **E2E tests:** Playwright

```bash
npm run test          # unit tests
npm run test:e2e      # end-to-end tests
npm run test:coverage # coverage report
```

All tests must pass before merging to `main`.

---

## Linting & Formatting

_Update once tooling is configured._

```bash
npm run lint          # ESLint
npm run format        # Prettier
npm run typecheck     # tsc --noEmit
```

Configure these in CI so they run on every push.

---

## Deployment

_Update once the deployment target is chosen._

### Vercel (recommended for Next.js)

1. Connect the GitHub repo to Vercel.
2. Set environment variables in the Vercel dashboard.
3. Every push to `main` auto-deploys to production.
4. Every PR gets a preview deployment URL.

### Manual build

```bash
npm run build
# Deploy the `out/` or `.next/` directory per hosting provider docs
```

---

## Content Management

Portfolio content (projects, experience, skills) should live in structured data files rather than being hardcoded in components. This makes it easy to update without touching UI code.

Example approach:

```
src/data/
├── projects.ts    # Array of project objects
├── experience.ts  # Work history
└── skills.ts      # Skills list
```

Define TypeScript interfaces for each data shape and import them into components.

---

## Accessibility

- All images must have descriptive `alt` text.
- Interactive elements must be keyboard-navigable.
- Use semantic HTML (`<nav>`, `<main>`, `<section>`, `<article>`, etc.).
- Ensure color contrast meets WCAG AA (4.5:1 for normal text).
- Test with a screen reader before shipping significant UI changes.

---

## Performance

- Optimize all images (use `<Image>` in Next.js, or `sharp` for preprocessing).
- Lazy-load below-the-fold content.
- Minimize JavaScript bundle size — audit with `next build` output or `vite-bundle-visualizer`.
- Target Lighthouse scores: Performance ≥ 90, Accessibility = 100, Best Practices ≥ 90, SEO ≥ 90.

---

## AI Assistant Notes

When working in this repo as an AI assistant:

1. **Read before editing.** Always read a file before modifying it.
2. **Stay in scope.** Only change what was asked. Don't refactor surrounding code unless explicitly requested.
3. **Branch discipline.** Work on the designated `claude/...` branch; never push directly to `main`.
4. **No secrets.** Never write API keys, tokens, or passwords into source files.
5. **Update this file.** When the tech stack is confirmed or project structure changes significantly, update the relevant sections of this CLAUDE.md.
6. **Commit messages.** Use conventional commits (see above).
7. **Ask before deleting.** If you're unsure whether a file is still needed, ask rather than delete.

---

## Updating This File

This file should be kept current. Update it when:

- The tech stack is chosen or changes
- New scripts, tools, or workflows are added
- Naming or structural conventions are established or changed
- Deployment target changes
- A new team member or AI session needs onboarding context
