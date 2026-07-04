# Portfolio — Next.js · Tailwind CSS · Framer Motion

A dark, glassmorphic, neon-accented personal portfolio. Single-page layout with
eleven sections, scroll-triggered motion, a 3D-tilting hero card, animated
skill bars, filterable projects, and a working contact form endpoint.

## Tech stack

- **Next.js 14** (App Router)
- **Tailwind CSS** for styling and design tokens
- **Framer Motion** for animation
- **lucide-react** for icons

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

```bash
npm run build   # production build
npm run start   # serve the production build
```

## Project structure

```
app/                  Routes, layout, global CSS, API route, SEO files
  layout.js           Fonts, metadata, JSON-LD, persistent chrome
  page.js             Composes all sections in order
  globals.css         Design tokens, glass/neon utility classes
  api/contact/route.js  Contact form endpoint (see "Wiring the contact form")
  sitemap.js / robots.js

components/
  layout/             Navbar, Footer, cursor, particles, aurora bg, back-to-top, loader
  sections/           One file per page section (Hero, About, Skills, ...)
  ui/                 Reusable primitives (GlassPanel, TiltCard, SkillBar, ...)

data/                 Plain-object content files — edit these, not the components
hooks/                useMousePosition, useTypingEffect
lib/utils.js          Small shared helpers
```

## Customize your content

Everything you'll want to change lives in `data/`:

| File                    | Controls                                   |
| ------------------------ | ------------------------------------------- |
| `data/profile.js`        | Name, roles, bio, stats, resume path, availability |
| `data/social.js`         | Social links (GitHub, LinkedIn, etc.)      |
| `data/skills.js`         | Skill categories and proficiency levels    |
| `data/projects.js`       | Project cards + filter categories          |
| `data/experience.js`     | Work timeline                              |
| `data/education.js`      | Degrees / courses                          |
| `data/certificates.js`   | Certifications                             |
| `data/services.js`       | Services offered                           |
| `data/testimonials.js`   | Client quotes                              |

No JSX edits are required for standard content changes.

## Replace the placeholder assets

- **Resume**: swap `public/resume.pdf` for your real PDF (same filename), or
  change `resumeUrl` in `data/profile.js`.
- **Open Graph image**: add `public/og-image.png` (1200×630) for social link
  previews — referenced in `app/layout.js`.
- **Favicon**: add `public/favicon.ico`.
- **Domain**: replace `https://example.com` in `app/layout.js`, `app/sitemap.js`
  and `app/robots.js` with your real domain once deployed.

## Wiring the contact form

`app/api/contact/route.js` validates and currently just logs submissions to
the server console. Connect it to a real provider — a few common options:

- **[Resend](https://resend.com/docs/send-with-nextjs)** — send from the route handler with an API key.
- **Nodemailer + SMTP** — send directly from the route handler.
- **Formspree / EmailJS** — skip the API route and POST from the client instead.

## Notes on features

- **Dark mode**: the site is dark-themed by default (no light-mode toggle is included, since the whole visual system — glass, neon glow, aurora background — is designed around a dark canvas).
- **Custom cursor**: automatically disables itself on touch devices (`pointer: coarse`) and respects `prefers-reduced-motion`.
- **Particles / motion**: all continuous animations respect `prefers-reduced-motion: reduce`.
- **GitHub links**: each project card links out to `github` / `live` URLs defined per-project in `data/projects.js`. Point these at your real repos and deployed URLs.

## Deploying

The project is a standard Next.js app — deploys as-is to
[Vercel](https://vercel.com/new), Netlify, or any Node hosting.
