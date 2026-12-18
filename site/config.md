---
title: "[Two Spaces]"
description: Travel stories, photography, tech, and notes from a curious life.
url: https://amitkul.in
locale: en
author:
  name: Amit Kulkarni
  bio: Solution Architect, photographer, traveler, and builder of thoughtful things.
  url: https://amitkul.in
navigation:
  - title: Articles
    url: /posts
  - title: Notes
    url: /notes
footerLinks:
  - title: About
    url: /about
  - title: Now
    url: /now
  - title: Colophon
    url: /colophon
social:
  - name: GitHub
    url: https://github.com/ak0r
    username: ak0r
    category: Building
    description: Code and open source work.
    icon: github
  - name: Codeberg
    url: https://codeberg.org/amitk
    username: amitk
    category: Building
    icon: codeberg
  - name: RSS
    url: /rss.xml
    category: Writing
    description: Subscribe to new posts and notes.
    icon: rss
heroText: Travel stories, field notes, photography, tech, and everything that sparks curiosity.
footerCredits: © Amit Kulkarni
postsPerPage: 8
recentPosts: 4
showLogo: false
browse:
  dimensions:
    - key: published
      slug: years
      title: Years
    - key: category
      slug: categories
      title: Categories
    - key: tags
      slug: tags
      title: Tags
    - key: trip
      slug: trips
      title: Trips
    - key: place
      slug: places
      title: Places
---
This file lives in the Obsidian vault alongside the rest of the content — edit the frontmatter above like any other note. Only the frontmatter is read by the site.

## Site Configuration Reference

> [!NOTE]
> **This file lives in your Obsidian vault alongside the rest of your content.**
> Edit the frontmatter above like any other note. Only the frontmatter is read by the site (via `getConfig()` in `src/utils/config.ts`). Everything below the frontmatter is for your reference only and is never rendered publicly.
>
> The file's own filename gives it its identifier (`config`) — **do not add an `id` field**.

---

## How Configuration Merging Works

Frontmatter defined in this file is merged over the theme defaults in `src/site.config.ts`:

- **Selective Overrides**: Only specify the fields you wish to override.
- **Deep Merge on `author`**: The `author` object merges one level deep (setting just `author.avatar` will not wipe out `author.name`).
- **Full Replacement on Arrays & Objects**: Everything else (`headerLinks`, `footerLinks`, `socialLinks`, `browse.dimensions`, etc.) is a **full replacement**, not a merge. To add a link, provide the complete list.

---

## Field Reference

### Basic Site Metadata

| Field | Type | Description |
| :--- | :--- | :--- |
| `title` | `string` | The title of your site. Used in the site header, HTML `<title>` tag, OpenGraph cards, and RSS feed. |
| `description` | `string` | Default meta description for the homepage and fallback for pages/posts without a description. |
| `locale` | `string` | Language code (e.g. `en`, `en-IN`, `mr`). Sets the `<html lang="...">` attribute and localized dates. |

---

### Author Information

Merges with defaults in `src/site.config.ts`.

| Field | Type | Description |
| :--- | :--- | :--- |
| `author.name` | `string` | Display name of the author. Used in structured data (JSON-LD) and About/Author blocks. |
| `author.url` | `string` | (Optional) Link to author's personal website, profile, or portfolio. |
| `author.avatar` | `string` | (Optional) Path to avatar image (e.g. `/images/avatar.svg` or `/avatar.png`). Appears in the site header and author blocks. |

---

### Navigation & Footer Links

Arrays of `{ label, url }`. Providing these completely overrides default links.

| Field | Type | Description |
| :--- | :--- | :--- |
| `headerLinks` | `array` | Top navigation links displayed in the header. Set to `[]` to remove all header links. |
| `footerLinks` | `array` | Secondary links displayed at the bottom of the footer (e.g. `/now`, `/colophon`, `/rss.xml`). |
| `socialLinks` | `array` | Social profile links displayed in the footer (e.g. Mastodon, GitHub, BlueSky). |
| `footerCredits` | `string` | (Optional) Custom credit text appearing before the footer links (e.g. `Built with Tiny`). |

---

### Browse Dimensions (`browse.dimensions`)

Configures multi-dimensional taxonomy browsing on the `/browse` page.

Each dimension maps a frontmatter property from your posts to an interactive browse index:

| Subfield | Type | Description |
| :--- | :--- | :--- |
| `key` | `string` | The frontmatter property key in post Markdown files to index (e.g. `tags`, `published` for year grouping, or custom metadata keys like `topic`, `category`, `countries`). |
| `slug` | `string` | The URL path segment under `/browse/` (e.g. `tags` creates `/browse/tags/[tag]`, `years` creates `/browse/years/[year]`). |
| `label` | `string` | Human-readable title displayed on the `/browse` directory page. |
