# Content

Every blog post and project is one MDX file. Markdown for the writing, plus
the shared components below wherever you want an image, a video, or a break.
Each file becomes its own page at build time; there is no database.

```
content/blog/<slug>.mdx        →  /blog/<slug>
content/projects/<slug>.mdx    →  /projects/<slug>
public/blog/<slug>/            images for that post (cover.jpg, 1.jpg, …)
public/projects/<slug>/        images and videos for that project
```

The slug is the filename: lowercase, words joined with `-`. Lists are sorted by
`date`, newest first.

Retired posts live in `content/archive/` (not built or served). See its README
to restore one.

## Blog post

```mdx
---
title: "Claude Code is the future"
date: 2026-03-17
cover: "/blog/claude-code-is-the-future/cover.jpg"
---
The writing, in markdown. Start sections at `##`; the page supplies the title.

<Figure src="/blog/claude-code-is-the-future/1.png" caption="Optional caption" />
```

| Field   | Required | Notes |
|---------|----------|-------|
| `title` | yes | |
| `date`  | yes | `YYYY-MM-DD` |
| `cover` | no  | Shown at the top of the post and as its thumbnail. |

## Project

```mdx
---
title: "Tandem"
date: 2026-06-12
summary: "One or two sentences. Shown under the title and on the cards."
cover: "/projects/tandem/cover.jpg"
youtube: "ztsJ87zMOS0"
featured: true
links:
  - label: "GitHub"
    href: "https://github.com/jaximus808/andr"
---
The full write-up, in markdown.
```

| Field       | Required | Notes |
|-------------|----------|-------|
| `title`     | yes | |
| `date`      | yes | `YYYY-MM-DD` |
| `summary`   | yes | Plain text. |
| `cover`     | no  | Card thumbnail and page hero. Use a 16:9 image if you can. |
| `youtube`   | no  | Video id. Replaces the cover as the page hero (the cover stays the poster and thumbnail). |
| `featured`  | no  | `true` marks it Featured. |
| `links`     | no  | List of `{ label, href }`, shown under the summary. |
| `hideCover` | no  | `true` leaves the hero out, for a page whose body leads with its own media. |

`legacyId` / `legacyName` on migrated entries feed the redirects from the old
database URLs (see `next.config.js`). Leave them alone; new files don't need them.

## Components

Use these instead of raw `<img>` or one-off markup. Each one keeps every image
in the same framed box, and media is always exactly as wide as the text, so a
page reads as one piece however the sources were sized. They are registered in `components/content/MdxContent.tsx`, so no import
is needed.

**`<Figure>`**: one image.

```mdx
<Figure src="/blog/x/1.jpg" />
<Figure src="/blog/x/2.jpg" caption="The first prototype" />
<Figure src="/projects/x/board.png" ratio="wide" fit="cover" />
```

- `ratio`: `standard` 3:2 (default) · `wide` 16:9 · `square` · `tall` 4:5
- `fit`: `contain` (default) shows the whole image over a soft blurred fill;
  `cover` crops to fill the frame
- A markdown image `![caption](/path.jpg)` on its own line renders as a Figure too.

**`<Gallery>`**: several images side by side, identical square frames.

```mdx
<Gallery images={["/blog/x/1.jpg", "/blog/x/2.jpg"]} caption="Before and after" />
<Gallery images={["/a.jpg", "/b.jpg", "/c.jpg"]} columns={3} />
```

**`<Video>`**: 16:9. YouTube loads only on click; files can loop silently.

```mdx
<Video youtube="ztsJ87zMOS0" />
<Video src="/projects/x/demo.mp4" poster="/projects/x/demo.jpg" loop />
```

**`<Divider />`** / **`<Divider label="Part two" />`**: a section break.

**`<PullQuote cite="optional">`**: lifts one line out of the text. Put the
line on its own between the tags; written on one line, MDX nests the quote's
`<figure>` inside a `<p>`, which is invalid HTML.

```mdx
<PullQuote cite="optional">
The artifact is the shared memory.
</PullQuote>
```

**`<Callout title="Update">`**: an aside or note.

**`<Diagram>`**: an interactive Anatomy figure (an isometric drawing built with
the anatomy skill) as wide as the text, with the same caption as a Figure.

```mdx
<Diagram src="/blog/x/figures/fig-1.html" title="The teleop loop" caption="One frame, end to end" />
<Diagram src="/projects/x/figures/rig.html" title="Test rig" size="hero" />
```

- `src`: a standalone figure page under `public/<kind>/<slug>/figures/`. It
  loads lazily in a frame that sizes itself to the page.
- `title`: what it shows, for screen readers (falls back to the caption).
- `size="hero"` gives a centrepiece more room above and below; it stays the
  width of the text like all media.
- The figure page handles its own motion, including `prefers-reduced-motion`.

**`<Tweet>`**: a post on X, embedded with X's own widget (dark theme, centred,
"do not track"). Until it loads, or if it can't, a quiet card links to the post.

```mdx
<Tweet id="2116727410972590380" />
<Tweet id="2116727410972590380" caption="Where this started" />
```

**`<TweetGrid>`**: several posts on X side by side, two columns (one on a
phone). X cuts a long post short with its own "Show more" link.

```mdx
<TweetGrid ids={["2126750247309426780", "2015883857489522876"]} caption="Four reports" />
```

- `id`: the number at the end of the post's `x.com/<user>/status/<id>` link.

### Project-specific embeds

Interactive pieces made for one page live in `components/content/embeds/` and
get added to the map in `MdxContent.tsx`. Example: `<TandemBoardDemo />`, a live
recreation of Tandem's claim race, used on `projects/tandem.mdx`. Honor
`prefers-reduced-motion` (see `lib/usePrefersReducedMotion.ts`).

## Writing with the writer

For anything longer than a quick fix, write in the writer: a local editor that
looks like the site, so posts and projects are formatted without typing
markdown (images, galleries, video, code, tables, callouts, and requests for
Anatomy figures). It lives in `tools/writer/` and is never deployed. Ask
Claude to "open the writer" (the `write` skill), or run
`npm --prefix tools/writer run dev` and open http://localhost:4310.

Drafts autosave to `tools/writer/drafts/<kind>/<slug>/` (not committed). When
one is ready, `npm --prefix tools/writer run build-draft -- <kind>/<slug>`
writes `content/<kind>/<slug>.mdx` and copies its images and figures into
`public/<kind>/<slug>/`; the skill does that, checks the page, and follows
the publishing rules.

## Checking your work

```
npm run build
```

The build compiles every MDX file and fails with the file name if frontmatter
is missing or a component is misspelled. `npm run dev` and open the page to
look at it.
