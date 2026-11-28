# Drafts On The Live Site

## Overview

Drafts and published posts are built into the same site. Drafts are hidden from listings and direct article views
unless the URL contains `?drafts`, for example `/?drafts` or `/how-i-work-with-agents?drafts`.

## Authoring

- Keep draft files in `content/posts/` named `*.draft.md`, or set `draft: true` in a post's frontmatter.
- A `.draft` filename suffix is removed from the generated slug: `notes.draft.md` becomes `/notes`.
- To publish, remove the `.draft` suffix or the frontmatter flag, then commit and push `main`.
- The enhancer workflow still applies enhanced text to the draft file; preview it with `?drafts` before publishing.

## Behavior

- `/` and other post listings hide drafts by default; adding `?drafts` includes them and labels them "Draft".
- Links from a draft-enabled listing keep `?drafts` so the preview continues to work when navigating.
- A direct draft URL renders only with `?drafts`; without it the article route redirects to `/404`.
- Draft listings and articles set noindex metadata, and drafts are excluded from `sitemap.xml`.

## Limitation

A static site cannot protect content. The generated draft HTML is served by the host to anyone who knows or guesses
the URL, and client-side filtering does not hide it from `curl` or crawlers. `?drafts` is a visibility convention,
not access control: never put secrets or unreleased sensitive material in a draft.

## Verification

```sh
npm test
npm run build
npm run preview
```

Then check `/` (draft absent), `/?drafts` (draft listed), `/<slug>?drafts` (draft readable), and `/<slug>` (redirect).
`curl http://localhost:3000/sitemap.xml` must not contain the draft slug when `VITE_SITE_URL` is configured.

---
Last updated: 2026-11-28
