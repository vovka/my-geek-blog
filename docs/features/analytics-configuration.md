# Analytics Configuration

## Overview

The content repository supplies consent-gated GA4 and Microsoft Clarity settings to `blog-engine` for the single
production site. Analytics is disabled by default and receives values only through `VITE_ANALYTICS_*` build variables.

## Key Files And Structure

- `blog.config.js`: instance-owned consent policy and Giscus comments.
- `.env.example`: local validation template; copy it to ignored `.env.local` and add local IDs only if needed.
- `.github/workflows/deploy.yml`: passes profile, robots policy, and analytics variables from the production
  repository's GitHub Pages environment into the pinned workspace build.
- `geek-blog.lock.json`: pins the exact canonical public engine revision.
- `content/pages/privacy.md`: explains analytics and records policy blockers.
- `content/pages/contact.md`: avoids publishing invented contact details.

## How It Works

1. The engine loads whitelisted variables from the content repository and resolves them above the thin instance
   config.
2. The engine checks `enabled`, the current hostname, ID formats, and stored consent before loading either SDK.
3. The engine derives canonical and sitemap URLs from `VITE_SITE_URL` and applies the configured robots policy.
4. Draft listings and draft articles set route-level noindex, and drafts are omitted from the sitemap.

## Configuration

Set the variables listed in `.env.example`. GA4 measurement IDs and Clarity project IDs are browser-visible
identifiers, but populated local files are still ignored to prevent accidental environment mixing.

Configure the production `github-pages` environment as follows:

| Site URL | Profile | Robots | Analytics |
| --- | --- | --- | --- |
| `https://blog.shcherbyna.me` | `production` | indexable | production IDs and host |

Keep `VITE_SITE_PROFILE=production` and `VITE_ROBOTS_INDEX=true` for the deployed build. The values are mutable
GitHub environment variables, so treat the profile, robots policy, URL, allowed host, and provider IDs as one atomic
environment configuration.

The exact reviewed commit lives in `geek-blog.lock.json` and must belong to `geek-blog/blog-engine`. Deployment,
local builds, and development all use that canonical pin through the same Yalc workspace.

## Testing Strategy

Run `npm test` for content processing plus a production build. With `.env.local` populated, verify disabled,
reject, accept, saved-consent, and SPA page-view scenarios in browser developer tools before enabling the deployed
analytics configuration.

Verify that `robots.txt` is indexable and that canonical/sitemap URLs contain only `blog.shcherbyna.me`. Check that
draft slugs are absent from the sitemap and that their static HTML carries a noindex robots tag. Use `/?drafts` to
preview draft content locally without affecting published listings.

## Important Patterns And Pitfalls

- Keep environment parsing in the engine rather than duplicating it in `blog.config.js`.
- Keep GA4 automatic history page views disabled because the engine sends SPA page views explicitly.
- Keep enhancement/API secrets out of the content repository.
- Keep `blog.config.js` Giscus canonical backlinks on the production hostname.

## Known Issues Or Future Improvements

- Deep links to draft routes rely on generated static HTML plus client-side routing; the query-string filter is not
  access control.

---
Last updated: 2026-11-28
