# Umais Nisar: portfolio

The source of my personal portfolio site: a static, animation-led showcase of my projects, built for anyone deciding whether to work with me.

**Live: [myportfolio-coral-nu-32.vercel.app](https://myportfolio-coral-nu-32.vercel.app)**

![Next.js 16](https://img.shields.io/badge/Next.js-16-black)
![React 19](https://img.shields.io/badge/React-19-149eca)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-13-ff0055)

![Portfolio home page: the headline "I make the web move." in large off-white type on a near-black background with a faint dot grid, navigation along the top, and View Work and Contact buttons](docs/screenshots/home.png)

## What it does

- One long home page: introduction, about, selected work, expertise, experience and contact.
- A case-study page for each project, generated from a single data file.
- A dot field behind the headline that reacts to the cursor and ripples on click.
- Full-screen wipes between pages, a custom cursor on desktop, and a light theme toggle.
- A 404 page with a small game on it.

## How it is built

Next.js App Router with TypeScript and Tailwind CSS. There is no backend, no API and no environment variables. [Framer Motion](https://www.framer.com/motion/) handles reveals, scroll-linked movement and transitions; [Lenis](https://github.com/darkroomengineering/lenis) handles smooth scrolling.

### Decisions worth reading

**The hero is a small physics simulation, not a library.** [`HeroCanvas.tsx`](components/sections/HeroCanvas.tsx) draws a grid of dots on a 2D canvas. Each dot has a position and velocity, is pushed by the cursor, and springs back to its place. It caps the pixel ratio at 2, rebuilds on resize, and stops its animation loop when the hero scrolls out of view.

**Page transitions wait for the route, not a timer.** [`TransitionProvider.tsx`](components/providers/TransitionProvider.tsx) moves through three phases: cover the page, change the route underneath, then reveal once the new path has rendered. [`TransitionLink.tsx`](components/ui/TransitionLink.tsx) leaves modified clicks alone, so opening a link in a new tab still works.

**Reduced motion is a real mode.** With `prefers-reduced-motion` set, smooth scrolling never starts, the canvas draws a still frame, the custom cursor is off, and page transitions become plain navigation. The media-query hook in [`hooks.ts`](lib/hooks.ts) uses `useSyncExternalStore` so it is safe to render on the server.

**Content is separate from presentation.** Projects, experience, skills and contact details come from typed files in [`data/`](data). Adding an entry to [`projects.ts`](data/projects.ts) creates its case-study page, home page feature, next-project link and sitemap entry.

The saved theme is applied by a short inline script before first paint, so the page does not flash the wrong colours.

## Run it locally

Next.js 16 needs Node 20.9 or later.

```bash
git clone https://github.com/UmaisNisar/MyPortfolio.git
cd MyPortfolio
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
npm run lint
```

## Editing content

| File | What it holds |
| --- | --- |
| `data/site.ts` | Name, role, contact details, social links, site URL |
| `data/projects.ts` | Projects and case-study copy |
| `data/experience.ts` | Experience, education and certifications |
| `data/skills.ts` | Expertise categories |

To add a project, add an entry to `data/projects.ts` and put its poster in `public/projects/`. To change the accent colour, edit `--accent` in `app/globals.css`; the SVG posters, the hero canvas and `app/opengraph-image.tsx` set their colours separately.

## Project layout

```
app/                    routes, layout, social image, sitemap, robots
app/work/[slug]/        case-study pages
components/animations/  reveal, parallax, scramble, counter and magnetic effects
components/providers/   smooth scroll, preloader, page transitions
components/sections/    home page sections
components/ui/          cursor, scroll progress, transition link
data/                   projects, experience, skills, site details
lib/                    motion constants and hooks
public/projects/        poster artwork
```

## Accessibility

There is a skip link, a visible keyboard focus style and labelled icon buttons. Decorative layers are hidden from screen readers. The custom cursor only appears on devices with a precise pointer.

## Status and limitations

- The site is live. There are no automated tests; linting and TypeScript are the only checks.
- A short preloader (about two seconds, much less with reduced motion) runs on each full page load.
- GSAP is still a dependency, but only to drive Lenis from a shared clock. No section uses ScrollTrigger animations any more, so it could be removed.
