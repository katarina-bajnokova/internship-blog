# Internship Blog

A weekly blog documenting my internship at [EHPA](https://ehpa.org/) (Feb–May 2026), written for my International Digital Experience Design programme. Each post covers what I worked on, the skills I used, what I learned and what I planned next. Confidential information is left out in agreement with my supervisor.

**Live site:** https://katarina-bajnokova.github.io/internship-blog/

## Features

- 14 weekly posts written in Markdown, published as static pages
- **Typed content collection:** each post's frontmatter (period, skills used, deadlines met, reflections, next steps) is validated with a Zod schema, so a malformed post fails the build instead of rendering broken
- Posts sorted by week number, with an RSS feed and sitemap
- Custom Sass design tokens and typography; images and screen-recording videos of the website redesign work
- Built and deployed to GitHub Pages by GitHub Actions on every push to `main`

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Astro 5 (static site), MDX |
| Content | Astro Content Collections, Zod schema |
| Styling | Sass (SCSS), design tokens |
| Language | TypeScript, Markdown |
| CI/CD | GitHub Actions → GitHub Pages |

## Project structure

```text
src/
├── content/blog/        # One Markdown file per week
├── content.config.ts    # Frontmatter schema for posts
├── layouts/             # Blog post layout
├── pages/               # Home page, post routes, RSS feed
└── styles/              # Global styles and tokens
public/                  # Images, videos, fonts
.github/workflows/       # Build and deploy to GitHub Pages
```

## Run it locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev       # http://localhost:4321/internship-blog/
npm run build     # static build in dist/
```

## Adding a post

Create `src/content/blog/YYYY-MM-DD-week-NN.md` with the frontmatter fields defined in `src/content.config.ts` (title, pubDate, periodStart, periodEnd, skillsUsed and the reflection fields). The build checks every field.
