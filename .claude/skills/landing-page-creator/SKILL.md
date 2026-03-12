---
name: landing-page-creator
description: Build a complete, production-ready landing page. Use when the user wants to create or scaffold a landing page — whether for a portfolio, product, SaaS, or personal brand.
---

# Landing Page Creator Skill

Scaffold and implement a complete, accessible, responsive landing page. Works with Next.js, Astro, SvelteKit, or plain HTML/CSS/JS depending on what's already in the project.

## Workflow

Make a todo list for all the tasks below and work through them one at a time.

---

### 1. Discover Project Context

Read the current project to understand what's already in place:

- Check `CLAUDE.md`, `README.md`, and `package.json` for framework, styling, and conventions.
- Identify the package manager (`npm`, `pnpm`, `yarn`).
- Note the framework: Next.js, Astro, SvelteKit, Vite + React, or plain HTML.
- Check for existing `src/` structure, components, styles, and data files.
- If none of these exist, treat the project as a blank slate and ask the user which framework they prefer (default: **Next.js + Tailwind CSS + TypeScript**).

---

### 2. Gather Requirements

Ask the user for the following (collect all in one message to minimise back-and-forth):

1. **Purpose** — portfolio, product/SaaS landing page, event page, personal brand, other?
2. **Sections wanted** — pick from the list below, or say "all":
   - Hero (headline, sub-headline, CTA button)
   - About / Bio
   - Projects / Work
   - Skills / Tech stack
   - Experience / Timeline
   - Testimonials
   - Pricing
   - Contact form
   - Footer with social links
3. **Name / headline** — what should the hero say?
4. **Color scheme** — e.g. "dark with purple accents", "clean white", "minimal monochrome". Default: neutral light with a single accent color.
5. **Any existing content** — do they have a projects list, bio text, etc. ready?

If the user says "just do it" or "use defaults", proceed with:
- Sections: Hero, About, Projects, Skills, Contact, Footer
- Neutral light theme with a blue/indigo accent
- Placeholder content that is easy to swap out

---

### 3. Design Component Architecture

Plan the file structure before writing any code. For a Next.js project:

```
src/
├── app/
│   ├── page.tsx            # Assembles all sections
│   ├── layout.tsx          # Root layout with metadata
│   └── globals.css         # Tailwind base + custom properties
├── components/
│   ├── Hero.tsx
│   ├── About.tsx
│   ├── ProjectCard.tsx
│   ├── Projects.tsx
│   ├── Skills.tsx
│   ├── Contact.tsx
│   └── Footer.tsx
└── data/
    ├── projects.ts         # Project objects
    ├── skills.ts           # Skills list
    └── experience.ts       # (optional) Work history
```

Adapt the structure for other frameworks (Astro components, Svelte components, etc.).

---

### 4. Set Up (if needed)

If the project has no framework scaffold yet:

```bash
# Next.js + Tailwind (default)
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --no-git

# Astro alternative
npm create astro@latest . -- --template minimal --typescript strict --no-git
npm install @astrojs/tailwind tailwindcss
```

After scaffolding, verify `npm run dev` works before proceeding.

---

### 5. Implement Data Files

Create structured TypeScript data files under `src/data/`. Do not hardcode content in components.

**`src/data/projects.ts`** — example shape:
```ts
export interface Project {
  title: string;
  description: string;
  tags: string[];
  liveUrl?: string;
  repoUrl?: string;
  imageUrl?: string;
}

export const projects: Project[] = [
  {
    title: "Project Name",
    description: "Short description of what you built and why.",
    tags: ["React", "TypeScript", "Node.js"],
    liveUrl: "https://example.com",
    repoUrl: "https://github.com/user/repo",
  },
];
```

**`src/data/skills.ts`** — example shape:
```ts
export interface SkillGroup {
  category: string;
  items: string[];
}

export const skills: SkillGroup[] = [
  { category: "Languages", items: ["TypeScript", "Python", "SQL"] },
  { category: "Frameworks", items: ["React", "Next.js", "Node.js"] },
];
```

Fill with the user's actual content, or use clearly-labeled placeholder data.

---

### 6. Implement Components

Build each section as a named export in its own file. Follow these principles:

**Accessibility**
- Use semantic HTML: `<header>`, `<main>`, `<section>`, `<footer>`, `<nav>`.
- Every `<section>` must have an `aria-label` or `aria-labelledby`.
- All images need descriptive `alt` text (or `alt=""` for decorative images).
- Interactive elements must be keyboard-navigable and have visible focus styles.
- Color contrast must meet WCAG AA (4.5:1 for normal text, 3:1 for large text).

**Responsive design**
- Mobile-first. Start with small-screen layout, layer up with `md:` and `lg:` breakpoints.
- Navigation: hamburger menu on mobile, horizontal links on desktop.
- Images: use `next/image` (or `<img loading="lazy">`) with explicit `width`/`height`.

**Performance**
- Lazy-load below-the-fold sections with `loading="lazy"` or intersection observer.
- Minimize inline styles; use Tailwind utility classes.
- Avoid large layout shifts (set explicit dimensions on media).

#### Hero section checklist
- [ ] Full-viewport-height layout (`min-h-screen`)
- [ ] Name/headline as `<h1>`
- [ ] Sub-headline or tagline as `<p>`
- [ ] Primary CTA button (e.g. "View My Work" scrolling to Projects)
- [ ] Secondary CTA (e.g. "Download CV" or "Contact Me")
- [ ] Smooth scroll to sections on CTA click

#### Projects section checklist
- [ ] Grid of `ProjectCard` components (responsive: 1 → 2 → 3 columns)
- [ ] Each card: title, description, tag chips, live/repo links
- [ ] (Optional) Filter by tag

#### Contact section checklist
- [ ] Form with: Name, Email, Message fields
- [ ] Client-side validation (required fields, email format)
- [ ] Accessible labels (not just placeholders)
- [ ] Submit handler — use a service like Resend, EmailJS, or Formspree; or a simple `mailto:` fallback
- [ ] Success/error feedback to the user

#### Footer checklist
- [ ] Social links (GitHub, LinkedIn, Twitter/X, email) with recognizable icons or text
- [ ] Copyright notice with current year
- [ ] Keyboard-accessible links

---

### 7. Assemble the Page

In `src/app/page.tsx` (or equivalent), import and render all section components in order:

```tsx
import { Hero } from "@/components/Hero";
import { About } from "@/components/About";
import { Projects } from "@/components/Projects";
import { Skills } from "@/components/Skills";
import { Contact } from "@/components/Contact";
import { Footer } from "@/components/Footer";

export default function HomePage() {
  return (
    <main>
      <Hero />
      <About />
      <Projects />
      <Skills />
      <Contact />
      <Footer />
    </main>
  );
}
```

Update `src/app/layout.tsx` with:
- Correct `<title>` and `<meta name="description">`
- Open Graph tags for social sharing
- Canonical URL if known
- Font imports (Google Fonts via `next/font` or equivalent)

---

### 8. Validate

Run each of the following and fix any errors before proceeding:

```bash
# Type check
npm run typecheck    # or: npx tsc --noEmit

# Lint
npm run lint

# Build
npm run build

# Visual check — start dev server and review in browser
npm run dev
```

Check the following manually (or by reading the rendered output):
- [ ] All sections render without console errors
- [ ] No TypeScript errors
- [ ] Responsive layout looks correct at 375px, 768px, 1280px
- [ ] Keyboard navigation works (Tab through interactive elements)
- [ ] All links and CTAs are functional or clearly marked as placeholders

---

### 9. Commit and Push

Stage and commit all new files:

```bash
git add -A
git commit -m "feat: scaffold landing page with [list sections added]"
git push -u origin <current-branch>
```

Use conventional commits. If multiple logical units of work were done, split into separate commits (e.g. `feat: add hero and about sections`, `feat: add projects grid with filtering`).

---

## Wrap Up

In your final message, provide:

1. **Summary** — what was built, which sections, which framework/styling.
2. **File list** — all new files created.
3. **Validation results**
   - ✅/‼️ TypeScript (`tsc --noEmit`)
   - ✅/‼️ Lint (`npm run lint`)
   - ✅/‼️ Build (`npm run build`)
4. **Placeholder content** — list any sections that have placeholder copy/data the user should replace.
5. **Next steps** — suggested follow-on tasks:
   - Replace placeholder content in `src/data/`
   - Wire up contact form to a real email service
   - Add real images/screenshots to projects
   - Configure deployment (Vercel, Netlify, etc.)
   - Run Lighthouse audit and address any score below 90
