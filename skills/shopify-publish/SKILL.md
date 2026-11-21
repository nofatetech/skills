---
name: shopify-publish
description: Publish a Markdown note (e.g. from an Obsidian vault) as a Shopify blog article or a store page (with menu links and an accessibility check), headless, and upload images/GIFs/videos to Shopify Files for embedding. Use when asked to publish, post, update, or unpublish a blog post/article or a page (landing page, about page) on Shopify or "the website", to add a page to the site menu, or to put media on the store.
---

# Shopify blog and page publishing

`scripts/shopify.py` is a self-contained `uv` script (dependencies declared inline; `uv` installs them on first run). Run `scripts/shopify.py --help` for commands. Published state lives in the note's frontmatter, so re-publishing updates the same article.

## Setup (once)
A Shopify custom app (Dev Dashboard) with `read_content`/`write_content` access (plus `write_files` for uploads, and `read_online_store_navigation`/`write_online_store_navigation` to add pages to menus), installed on the store. Credentials come from env vars, or from the optional `~/.workbench/config.json` (`shopify_*` keys, shared with [ProjectOS Workbench](https://github.com/nofatetech/ProjectOSWorkbench)):

| Env var | Meaning |
|---|---|
| `SHOPIFY_STORE` | `name.myshopify.com` |
| `SHOPIFY_CLIENT_ID` + `SHOPIFY_CLIENT_SECRET` | app credentials (client-credentials grant; app and store in the same organization) |
| `SHOPIFY_ACCESS_TOKEN` | alternative: an Admin API token |
| `SHOPIFY_BLOG_ID` | default blog, `gid://shopify/Blog/…` (`check` lists them) |
| `SHOPIFY_AUTHOR` | author name for new articles |

Never print, cat, or echo the config file or these values; the script redacts secrets itself.

## Publish a note

1. **Note ready.** Frontmatter: `title`, `summary`, `tags`, `publish: draft`. The body may open with `# <title>`; the script drops that H1 because Shopify renders the title. If the vault has published posts already, match their frontmatter.
2. **Media hosted.** Every image/GIF/video is a Shopify CDN URL: `scripts/shopify.py upload FILE --alt "..."` prints the URL (the highest-quality MP4 for video). Embed images as `![alt](url)`; videos as raw HTML `<video src="url" controls playsinline preload="metadata"></video>`. The script refuses notes with local embeds.
3. **Dry run** — `scripts/shopify.py publish NOTE --dry-run`. Done when it prints `would create/update` with the right title, tags, and status.
4. **Push as draft** — `scripts/shopify.py publish NOTE --draft`. It writes `shopify_article_id`, `shopify_blog_id`, `shopify_store`, `publish`, `published_at`, `shopify_published_url` back into the note. Give the user the printed admin link to preview.
5. **Go live only on the user's explicit say-so** — `scripts/shopify.py publish NOTE --live`. Unpublish = `--draft` again.

Without `--draft`/`--live`, the note's `publish:` value decides (`publish`/`live`/`true` → live, anything else → draft).

## Publish a page (landing page, about page)

Same flow as an article, with `page` instead of `publish`. A page note has `type: page` and:

```yaml
type: page
title: "Page title"          # Shopify renders this as the page's only H1
handle: my-page              # URL: /pages/my-page
publish: draft               # draft | publish
template: contact            # optional: theme template suffix (e.g. `contact` shows the contact form)
description: "One sentence for search results (meta description)."
menu: [main-menu, footer]    # optional: menus to add the live page to
menu_title: My page          # optional: link label (default: the title)
menu_before: Contact         # optional: place it before this existing item (default: at the end)
```

1. **Don't start the body with an H1.** The title is the H1; use `##` for sections. (An H1 equal to the title is dropped for you.)
2. **Every image has alt text** and every link says where it goes. `page` refuses images without alt text and warns on "click here" links, skipped heading levels, and a second H1. A diagram's alt text should describe what it shows, and the text around it should not depend on seeing it.
3. **Media hosted.** Same as for articles: `upload`, then embed the CDN URL.
4. **Dry run** — `scripts/shopify.py page NOTE --dry-run` prints the plan, the menus, and any accessibility warnings.
5. **Push as draft** — `scripts/shopify.py page NOTE --draft`. Writes `shopify_page_id`, `shopify_store`, `shopify_published_url`, `publish` back into the note. Drafts are never added to menus.
6. **Go live only on the user's explicit say-so** — `scripts/shopify.py page NOTE --live`. This also adds the page to the menus named in `menu:` (or `--menu HANDLE`, repeatable); re-running does not duplicate the link. Unpublish = `--draft` (then remove the menu link by hand: this script only adds links).

`scripts/shopify.py menus` lists every menu handle and its items. A page whose handle already exists on the store but has no `shopify_page_id` in the note is refused, so a new note cannot overwrite another page.

After going live, fetch the page and check it: one H1, every `<img>` has alt, and (for `template: contact`) the form fields have labels. Contrast and keyboard behavior come from the theme and are not checked here.

## Facts
- `scripts/shopify.py check` verifies credentials, lists blogs, and marks the default.
- Live URLs print on the `myshopify.com` domain; Shopify redirects them to the store's primary domain.
- `[[wikilinks]]` become plain text: link to other posts with full URLs.
- A note with `audience: private`/`members`/`paid` is refused as live: Shopify articles are public.
- Products, themes, and email campaigns are out of scope.
