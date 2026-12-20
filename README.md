# metapreview

Paste a URL. See exactly how its link preview will render on X, Slack/iMessage, and LinkedIn — and what's missing — before you share it.

**Live:** https://metapreview.onrender.com

A link card is often the first impression a page makes, and it's assembled from tags most people never look at. When they're missing, the card comes out bare: no image, a truncated title, a description pulled from whatever text happened to be nearby. metapreview shows the card each platform would build, and names the tags that would fix it.

## Try it

Paste any URL and hit preview. Worth testing:

- Your own site — check the card before you post the link anywhere
- A page with no Open Graph tags — see the diagnostics list what to add
- A well-tagged page — compare how differently X, Slack, and LinkedIn render the same tags

## What it shows

- The link card as X, Slack/iMessage, and LinkedIn would each render it
- Diagnostics for what's missing or off: no `og:image`, no `twitter:card`, over-long titles, insecure image URLs, missing favicon, and more
- Every extracted tag, listed for inspection

## How it works

One Bun process serves the page and fetches the target URL server-side, so there are no CORS issues. It parses Open Graph, Twitter Card, and standard meta tags, then renders the three card variants from what it found. No accounts, no database, no history; stateless by design.

## Run it yourself

```bash
bun server.ts
# → http://localhost:3000
```

Requires [Bun](https://bun.sh). No dependencies to install.

## Limits, stated plainly

- Won't fetch private, loopback, or link-local addresses.
- Fetches time out after 8 seconds.
- Some sites block bots. When that happens, metapreview says so instead of pretending the page has no tags.
- Card renderings approximate each platform's current layout; platforms change theirs without notice.

## The series

metapreview is one of a set of tiny utilities — small tools, one job each:

- metapreview — see how a link looks when shared, and which tags are missing
- [jsontype](https://jsontype.onrender.com) — JSON in, TypeScript types out
- [redirectrace](https://redirectrace.onrender.com) — where a URL actually goes before it lands

More at [ziola.dev](https://ziola.dev).
