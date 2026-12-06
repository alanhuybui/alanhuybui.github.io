# Alan Huy Bui’s website

A personal site for engineering projects and short essays, built with Astro and Markdown. Astro generates static pages for GitHub Pages.

## Preview locally

1. Install Node.js 24. If you already use nvm, run `nvm install` in this directory to select the version in `.nvmrc`.
2. Run `npm ci` to install the versions in the lockfile.
3. Run `npm run dev` and open the address printed by Astro. The development server reloads as you edit.
4. Run `npm run build` to check what will be published. Run `npm run preview` afterward to serve that production build locally.

## Add a project or essay

Create a Markdown file in `src/content/projects/` or `src/content/essays/`. The filename becomes the URL, so use lowercase words separated by hyphens. Start with this format:

```markdown
---
title: A descriptive title
description: One sentence for the homepage.
date: 2026-12-06
draft: true
---

Write the body here. Use level-two headings for sections.
```

Entries appear newest first. The byline defaults to Alan Huy Bui. Add an `author` field to override it. A draft appears in local development and is omitted from the production homepage and generated article pages. Remove `draft: true` when the entry is ready. Draft files are visible in the source of a public repository, so keep private writing elsewhere.

The site includes a project note about this website and a draft example essay. Review the display name and introductory copy in `src/layouts/Site.astro` and `src/pages/index.astro` before publishing.

## Review and publish on GitHub Pages

1. Review the site on your branch. Open a pull request into `main` when you want GitHub to run the build check. Pull requests do not deploy.
2. When ready to publish, open the repository’s **Settings → Pages**. Under **Build and deployment**, select **GitHub Actions** as the source. GitHub Pages is available for public repositories on GitHub Free.
3. Merge the approved pull request into `main`. In the **Actions** tab, watch **Build and deploy to GitHub Pages**. If Pages was enabled after the merge, run the workflow manually on `main`.
4. Open the deployment URL shown in the successful run. For this repository, the expected public address is https://alanhuybui.github.io/.

Later pushes to `main` automatically rebuild and deploy the site. Use a branch and pull request when you want to review edits first.
