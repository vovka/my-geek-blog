# Repository Guidance

This history is the Geek Blog content source for one deployment: `vovka/my-geek-blog` serves
`blog.shcherbyna.me`. Drafts ship on that site and are revealed only with `?drafts`.

- Depend only on `file:.yalc/blog-engine` at runtime.
- Pin the exact canonical `geek-blog/blog-engine` SHA in `geek-blog.lock.json`.
- Never depend on `vovka/blog-engine`; it is fallback-only.
- Keep `package-lock.json` tracked and `.yalc/`, `yalc.lock`, and `.geek-blog/` ignored.
- Use the same `npm run build` path locally and in Actions.
- Read the site URL, profile, robots policy, and analytics identifiers from the GitHub Pages environment.
- Keep draft posts out of sitemaps, listings, and indexable resources until their `.draft` marker is removed.
- Keep Giscus repository/category IDs stable when changing the repository path.
- Keep Giscus canonical backlinks on `https://blog.shcherbyna.me` in the production site.
- Use the private enhancer only through `npm run enhance` and `GEEK_BLOG_TOKEN`.

## Sharing Posts (distribution)

Every post must be shared with a tagged URL so the source is attributed in GA4 and Clarity.
Bare links from LinkedIn, Telegram or chat apps arrive with no referrer and show up as direct traffic.

- Format: `https://blog.shcherbyna.me/<slug>?utm_source=<platform>&utm_medium=social&utm_campaign=<slug>`
- Platforms: `linkedin`, `devto`, `hackernews`, `telegram`, `twitter`, `upwork`.
- When generating or finishing a post, output the ready-to-paste share URL for each platform
  the author asked for (default: `linkedin`).
- Never put UTM parameters in the post's canonical URL, sitemap, internal links, or Giscus backlink.
- Every post needs a non-empty `excerpt`; it becomes the `<meta name="description">` of the static page.
## Draft conventions

- Keep drafts in `content/posts/` as `*.draft.md` (or with `draft: true` frontmatter).
- Preview them at `/?drafts` and `/<slug>?drafts`; see `docs/features/drafts-query-param.md`.
- Query-string visibility is not access control: do not put secrets in drafts.

## Article conventions

- Every article starts with a TL;DR right after the front matter (and after the italic lead-in, if any), as a
  Markdown blockquote so it stands out from the body: `> **TL;DR:** one paragraph, 3–5 sentences.`
  Example: `content/posts/ai-can-govern-chaos-humans-cant-maybe-we-should-make-it-forget.md`.
