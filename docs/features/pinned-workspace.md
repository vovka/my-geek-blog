# Pinned Workspace

## Overview

The blog consumer uses the same exact canonical engine and command path in development and GitHub Actions.

## Key Files And Structure

- `scripts/geek-blog.js`: public exact-revision launcher.
- `geek-blog.lock.json`: canonical engine and optional enhancer pins.
- `package.json`: stable Yalc dependency and command surface.
- `.github/workflows/deploy.yml`: production build and Pages deployment.
- `.github/workflows/enhance-posts.yml`: optional entitled authoring workflow.
- `blog.config.js`: instance-only comments and consent settings.
- `docs/features/drafts-query-param.md`: draft authoring and preview workflow.

## Testing Strategy

Run `npm test` under Node 20, followed by `npm run doctor`. Verify `robots.txt` is indexable and that sitemap and
canonical URLs use `blog.shcherbyna.me`, with drafts excluded from the sitemap. Browser validation checks consent,
revocation, GA4/Clarity, historical Giscus discussions, and `?drafts` visibility for draft posts.

## Important Patterns And Pitfalls

- Do not restore `BLOG_ENGINE_REF` or a Git dependency rewrite.
- Do not add `blog-enhancer` to root dependencies.
- Do not reuse a non-production analytics profile in the deployment environment.
- Keep Giscus repository and category IDs stable.

---
Last updated: 2026-11-28
