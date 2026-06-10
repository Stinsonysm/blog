# Hello World: why this blog lives on GitHub

Every sysadmin knows the rule: the fewer moving parts, the fewer 3 AM phone calls. So when I added a blog to my website, I refused to add a server with it.

## How it works

This post is a plain Markdown file in a public GitHub repository. My website fetches it through a CDN and renders it in the browser. That is the entire stack:

- No database
- No admin panel to update
- No plugins to patch
- Version history on every post, for free

## Publishing a post

```bash
git add posts/en_my-new-post.md
git commit -m "new post"
git push
```

That is it. The commit *is* the publish button.

## The language trick

The filename prefix decides the language. `en_` files render left-to-right in English; `fa_` files render right-to-left in Vazirmatn. One blog, two languages, zero configuration.

> Nothing is impossible. Some things are just one commit away.

More notes from the workbench coming soon.
