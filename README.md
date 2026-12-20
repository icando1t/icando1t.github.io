# icando1t | Engineering Notes

Personal technical blog about cloud infrastructure, Kubernetes, security, and software engineering.

[Read the blog](https://icando1t.github.io/)

## Writing

Articles live in `src/content/blog/` as Markdown or MDX. Each article needs `title`, `description`, and `pubDate` in its front matter. Put cover images in `src/assets/` and use `heroImage` to reference them. Mermaid code blocks are rendered as diagrams on article pages.

## Development

```sh
npm ci
npm run dev -- --background
npm run astro -- dev status
npm run build
```

GitHub Actions deploys the site to GitHub Pages on pushes to `main`.

The site is built with Astro and its original blog starter, based on the [Bear Blog](https://github.com/HermanMartinus/bearblog/) theme.
