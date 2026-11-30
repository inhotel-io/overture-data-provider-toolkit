# Sharing the Toolkit presentation

The [30 November 2026 concept presentation](presentations/20261130%20-%20Overture%20Data%20Provider%20Toolkit%20Concept/) contains the Slidev project and its browser-ready snapshot. The deck README explains how to play the snapshot locally.

## Editable source

Reviewers can suggest edits to the deck’s `slides.md` in a PR. Authors can run `npm ci` and `npm run preview:slidev` with Node.js 24 LTS for a live local preview.

## Browser playback

Deploy the entire `previews/slidev/` directory, including its assets, to a dated URL and link to it from the repository README. Reviewers can open that URL and use the arrow keys without installing a plugin or Slidev. Use `npm run build:html` to refresh the snapshot after source edits. [Slidev hosting guide](https://sli.dev/guide/hosting)

Keep the playback URL restricted to the intended reviewers. Use privately published GitHub Pages if the organization has GitHub Enterprise Cloud and permits private Pages sites. Otherwise, serve the same static build through an approved authenticated host. Confirm reviewer access before sharing the URL. [GitHub Pages access control](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/about-privately-published-github-pages-sites)

Before publishing, confirm that the playback audience can see any included speaker notes and artwork. Slidev supports a `--without-notes` build when only the slides should be shared. [Slidev build options](https://sli.dev/guide/hosting#remove-speaker-notes)
