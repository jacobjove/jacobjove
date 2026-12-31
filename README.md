# jacobjove.org

Personal site for Jake Jove. Static [Astro](https://astro.build) site.

- `/` home, `/about` Meet Jake, `/principles` Principles, `/rides` Motorcycle rides.
- `src/content/essays/*.md`: essays (`title`, `description`, `date`, optional `draft: true`). A
  published essay is served at `/writing/<slug>/`. Drafts show only in `pnpm dev`.

```sh
pnpm install
pnpm dev      # http://localhost:4321
pnpm build    # dist/
```

Deploys to Cloudflare Pages on every push to `main` (`.github/workflows/deploy.yml`). Pull
requests only build.
