# StudyFlow: Tailwind CSS Landing Page

A responsive landing page for an imaginary study-planner app, built with **HTML and Tailwind CSS v4**.
Project 2 of my DigiSkills MERN learning journey.

**Live site:** https://sadia820.github.io/p2-tailwind-landing/

![StudyFlow screenshot](screenshot.png)

## Features

- Sticky navbar with a no-JavaScript mobile menu (`details` / `summary`)
- Hero section with responsive text sizes and a gradient glow
- Responsive feature grid (1, 2 or 3 columns)
- Pricing cards with a highlighted "Most popular" plan
- FAQ accordion with an animated + icon
- Automatic dark mode (follows the device setting)
- Custom brand colours, font and button classes with `@theme` and `@apply`

## What I practised

| Branch | Tailwind | Git / GitHub |
| --- | --- | --- |
| chore/setup-tailwind | Tailwind CLI, `input.css` vs `output.css` | Issues, `Closes #N`, `.gitignore`, `commit --amend` |
| feature/navbar | Flexbox, `sticky`, `hidden md:flex` | `git restore` |
| feature/hero | Grid, breakpoints, gradients, focus rings | `git stash` |
| feature/features-grid | Responsive grid, `group-hover:` | Merge conflict resolution |
| feature/pricing | `ring`, `scale`, absolute badge | Review suggestions |
| feature/faq-footer | `open:`, `group-open:` | Draft PR, labels, assignees |
| feature/dark-mode | `dark:` variant | Rebase and merge |
| style/custom-theme | `@theme`, `@apply` | `git revert` |
| docs/readme | Minified build | Tags and Releases |

## Run it locally

```bash
git clone https://github.com/sadia820/p2-tailwind-landing.git
cd p2-tailwind-landing
npm install
npm run dev
```

Then open `index.html` with Live Server.

## Build for production

```bash
npm run build
```

This creates a minified `css/output.css`.
