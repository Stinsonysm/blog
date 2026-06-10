# blog

Markdown posts for [hosseinkoofi.ir](https://hosseinkoofi.ir). The website reads this repo directly (via jsDelivr CDN), so committing here publishes a post. No build, no server.

## How to publish a post

1. Add a `.md` file to the `posts/` folder.
   The filename prefix sets the language:
   - `en_my-post-title.md` -> English (LTR)
   - `fa_my-post-title.md` -> Farsi (RTL)
2. Add an entry for it at the **top** of `posts.json` (newest first):

```json
{
  "file": "en_my-post-title.md",
  "title": "My Post Title",
  "date": "2026-06-10",
  "summary": "One or two sentences shown on the post card."
}
```

3. Commit. The site updates within a few minutes (CDN cache).

## Rules

- A post not listed in `posts.json` is invisible: that is how drafts work.
- Keep filenames lowercase, with dashes, no spaces: `fa_chera-linux.md`.
- Standard Markdown is supported: headings, lists, links, images, code blocks.
- Images: put them in an `images/` folder here and reference them with a full URL:
  `https://cdn.jsdelivr.net/gh/Stinsonysm/blog@main/images/photo.png`

## Structure

```
blog/
├── README.md
├── posts.json      <- the index, newest first
├── posts/
│   ├── en_hello-world.md
│   └── fa_salam-donya.md
└── images/         <- optional, for post images
```
