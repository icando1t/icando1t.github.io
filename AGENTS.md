## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## Technical articles

- Write technical articles in English for an engineering audience. Keep each article focused on one concrete problem, decision, or implementation. Use the actual primary topic in the title, even when the example spans several technologies.
- Use a concise, searchable title that names the key technology and communicates the reader's benefit. Open with a realistic engineering problem, explain the approach and its value, and tell readers what they will be able to do. Avoid generic introductions and unsupported claims about results or experience.
- Front-load the practical answer immediately after the opening problem. Name the decisive configuration fields and give readers a jump link to the complete example. Use a concise linked table of contents for multi-section articles and remove redundant explanations. Verify heading links for both Astro and DEV Community because their slug formats can differ.
- Organize the article around the problem, architecture or authentication/request flow, implementation, verification, troubleshooting, and key takeaways. Adapt the sections to the subject. Explain the engineering trade-offs, separate observed case-study facts from illustrative examples, and keep the author's technical evidence and code intact unless a correction is needed.
- Make examples reproducible. State assumptions, name the prerequisites and version-sensitive behavior, use explicit placeholders and safe example domains, label fenced code blocks, include verification commands and expected outcomes, and explain how to diagnose failures. Link to authoritative documentation for technical claims. Do not invent test results, production details, or credentials.
- Put the article in `src/content/blog/` with a descriptive filename. Use front matter with a clear `title`, a complete one- or two-sentence `description`, `pubDate`, relevant `tags` (up to four), and `heroImage` referencing a local asset in `src/assets/`. Retain the original publication date when editing and update `updatedDate`. Record `devtoId` if the article already exists on DEV Community. The page layout renders the title, so start the body with the introduction rather than duplicating the title as a Markdown H1.
- Prefer a topic-specific, wide cover image highlighting the central concept. Reuse an accurate, suitable architecture visual when it already exists, or generate a new cover via the DEV Community image API when available. Use `heroImageAlt` for informative cover diagrams. Keep diagrams with meaningful alt text and use Mermaid for technical flows where useful. Do not add a generic or unrelated cover.
- Use the image generation prompt in the next section for article covers and inline illustrations. Verify service names, arrows, ports, and labels against the article before accepting each image.
- Run `npm run build` after edits. Confirm that the article, cover, internal links, and diagrams render as intended. Keep API keys in the ignored `.env` file and never include them in articles, commits, logs, or generated assets.

## Article image generation prompt

Use this English prompt template for every generated article cover and inline technical illustration. Replace `{architecture}` with the actual components, connections, and labels explained in the article. Request a wide horizontal composition for covers and use a diagram size that keeps inline labels readable.

```text
Wide flat 2D cloud architecture illustration, white or very light blue-gray background, clean standard technology icons, restrained blue and orange accents. {architecture}. Use simple arrows and short legible labels, accurate service names and traffic directions, generous spacing, and a minimal vector infographic style. Avoid gradients, shadows, neon, 3D perspective, realistic computers, and decorative elements.
```

Prefer recognizable cloud service icons and common symbols such as gateways, Kubernetes clusters, pods, containers, certificates, locks, keys, documents, databases, and storage buckets. Keep the visual meaning accurate. For comparisons and detailed flows, clearly distinguish the paths and preserve the exact protocol names, ports, and resource relationships from the article. Validate the generated image visually and regenerate or correct it if labels or relationships are wrong. Keep screenshots and other technical evidence intact. If the image generation API is unavailable or returns a rate limit, render a flat vector architecture diagram locally using the same visual rules and exact component relationships.

## Publishing and sharing

- Treat the local Markdown and assets as the source files. When asked to publish to GitHub Pages, commit the intended changes and push to `main`, monitor the GitHub Actions deployment to completion, and verify the live article and cover.
- When asked to publish or update on DEV Community, use the Forem API with the `DEVTO_API_KEY` from `.env` as the `api-key` header and `Accept: application/vnd.forem.api-v1+json`. Extract the title, description, tags, and Markdown body from the local article; exclude Astro-only metadata from the API body. Upload local inline images to DEV Community or use existing verified public image URLs so the article displays correctly.
- Use `POST /api/articles` with `published: true` for a new article. Look up existing articles or use the recorded `devtoId` before publishing. Use `PUT /api/articles/{id}` to update an existing article and keep its existing publication state. Avoid duplicate posts. When the original article is live on this blog and syndicated elsewhere, set the DEV article's `canonical_url` to the verified original URL when appropriate.
- For a DEV cover, use `POST /api/images/generate` with a topic-specific prompt, or upload a local image using `POST /api/images` with multipart field `image`. Pass the returned absolute URL as `main_image` when creating or updating the article. Respect API limits, verify that the image is reachable, and save the cover locally for the Astro site.
- Verify the final DEV article using its public API and confirm the title, URL, publication status, tags, and cover. Return the article link to the user. Forem's current API spec is available at https://dev.to/api/v1/openapi.json.
- When asked to share an article on LinkedIn, write a short English post for a professional engineering audience. Start with the problem or a question, explain the practical benefit, summarize the concrete techniques in a few bullets, include the DEV article link, and use three to five relevant hashtags. Avoid unsupported experience or marketing claims. Share only when requested and verify publication; if the account is unavailable, provide the draft and a LinkedIn share link.
