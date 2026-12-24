# Next Blog

A personal blog built with Next.js. Posts are Markdown files with front matter that are rendered to static pages at build time.

Live site: https://next-blog-self.vercel.app/

## Features

- Home page and `/posts` page listing all posts, newest first, with formatted dates
- Static post pages at `/posts/[id]`, generated from `posts/*.md` with `getStaticPaths` / `getStaticProps`
- Markdown rendered to HTML with remark and remark-html; front matter (`title`, `date`) parsed with gray-matter
- JSON API route at `/api/blogs` that returns the sorted post metadata
- Custom 404 page

## Tech stack

- Next.js 16, React 19
- Node.js 24
- gray-matter, remark, remark-html, date-fns
- CSS Modules
- Hosted on Vercel

## Run locally

```bash
npm install
npm run dev      # development server on http://localhost:3000
npm run build    # production build
npm start        # serve the production build
```

## Adding a post

Create `posts/<id>.md` with front matter:

```markdown
---
title: "Post title"
date: "2021-01-01"
---

Post body in Markdown.
```

The file name (without `.md`) becomes the URL: `/posts/<id>`.

## Project structure

```
pages/            index.js, posts/index.js, posts/[id].js, api/blogs.js, 404.js
components/       Layout, date formatter, site title
lib/posts.js      Reads and parses Markdown posts
posts/            Blog posts (Markdown)
public/           Favicon and images
styles/           Global and utility CSS
```
