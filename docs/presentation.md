# Sharing the Toolkit presentation

The review deck should have two entry points from the repository README. **Edit the slides** opens the Markdown source on GitHub. **Play the presentation** opens the built deck in a browser with keyboard navigation.

## Editable source

In a follow-up PR, add the complete Slidev project under `docs/presentations/toolkit-stories/`. Keep slide content and speaker notes in `slides.md` and include the styles, slide components, artwork, fonts and their licenses, and npm manifest and lockfile needed to reproduce the build. Reviewers can suggest edits to `slides.md` in a PR. Authors can use Node.js 24 LTS, `npm ci`, and `npm run preview:slidev` for a live local preview.

## Browser playback

Build the 30 November 2026 presentation from a tagged source revision, for example `deck-2026-11-30`. Use `npm run build:html` and deploy the entire `previews/slidev/` directory, including its assets, to a dated URL. Version the playback URL so feedback can refer to the exact deck shown. Reviewers can open that URL and use the arrow keys without installing a plugin or Slidev. [Slidev hosting guide](https://sli.dev/guide/hosting)

Keep the playback URL restricted to the intended reviewers. Use privately published GitHub Pages if the organization has GitHub Enterprise Cloud and permits private Pages sites. Otherwise, serve the same static build through an approved authenticated host. Confirm reviewer access before sharing the URL. [GitHub Pages access control](https://docs.github.com/en/enterprise-cloud@latest/pages/getting-started-with-github-pages/about-privately-published-github-pages-sites)

Before publishing, confirm that the playback audience can see any included speaker notes and artwork. Slidev supports a `--without-notes` build when only the slides should be shared. [Slidev build options](https://sli.dev/guide/hosting#remove-speaker-notes)
