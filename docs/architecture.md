# Blog Deployment Architecture

`vovka/my-geek-blog` is the only deployment and serves `blog.shcherbyna.me`. Drafts are built into that same site and
appear only on URLs containing `?drafts`; see `docs/features/drafts-query-param.md`. The deployment path uses no
separate test site or test remote.

`blog.config.js` owns brand text, base path, the stable Giscus repository/category IDs, and the canonical comment
backlink. The backlink always points to `https://blog.shcherbyna.me`.

The repository's `github-pages` environment owns the site URL, the `production` profile, the indexable robots policy,
and the analytics hosts and IDs. `npm run build` hydrates the exact pinned public engine commit, processes Markdown
(including drafts), writes `robots.txt` and a sitemap that excludes drafts, then builds the site. Workflows never
rewrite manifests or delete locks.

Comments are stored in `vovka/my-geek-blog-comments`. The repository and category IDs stay stable so historical
Giscus discussions keep their mapping, and the migrated production article paths remain unchanged.

---
Last updated: 2026-11-28
