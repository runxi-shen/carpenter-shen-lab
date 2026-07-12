# Carpenter-Shen Lab

> [!IMPORTANT]
> **This repository has moved.** Development of the Carpenter-Shen Lab website now happens in the lab organization at
> **[carpenter-shen-lab/lab-website](https://github.com/carpenter-shen-lab/lab-website)**.
>
> The live website is hosted at **<https://carpenter-shen-lab.github.io/lab-website/>**.
>
> This repository is kept as a read-only archive of the early development history. Its GitHub Pages deployment has been retired.

Source code and content for the Carpenter-Shen Lab website at Purdue University.

## Tech Stack

- [Astro](https://astro.build/) — static site generator
- [Tailwind CSS](https://tailwindcss.com/) — utility-first styling
- [MDX](https://mdxjs.com/) — Markdown with components

## Development

```bash
npm install        # Install dependencies
npm run dev        # Local dev server at localhost:4321/carpenter-shen-lab
npm run build      # Production build to dist/
npm run preview    # Preview production build
```

## Deployment

The site now builds and deploys from the org repo on push to `main` via GitHub Actions.

- **GitHub Pages:** `https://carpenter-shen-lab.github.io/lab-website/`
- **Custom domain:** When ready, update `site` and `base` in `astro.config.mjs`

### Visibility Notes

- The **repository** is private (requires GitHub Pro or equivalent for Pages support on private repos).
- The **deployed site** on GitHub Pages is always publicly accessible, even from a private repo. There is no built-in way to restrict access to collaborators only.
- For collaborator-only access during development, alternatives include Cloudflare Pages + Access, Netlify with password protection, or Vercel with password protection.
