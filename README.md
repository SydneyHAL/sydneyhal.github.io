# UTS Human Augmentation Lab — website

Static site for GitHub Pages. No build step. Four design versions, one shared content file.

## Files
- `index-academic.html` — Academic / research (white, navy, blue)
- `index-ai-dark.html` — AI / futuristic (dark navy, cyan)
- `index-neuro.html` — Neuroscience / human augmentation (light, teal) ← recommended in the design guide
- `index-apple.html` — Apple-inspired minimalism (white, near-black, blue)
- `content.json` — ALL editable content (text, people, projects, grants, facilities). Every version reads this.
- `editor.html` — form-based editor. Change content, download content.json, replace it in the repo.
- `eeg.json` — real EEG recording (1–40 Hz) that drives the hero waveform.

## Choosing a version
Pick the one you like and copy it to `index.html` (that becomes the page served at your site root).
The other three can stay in the repo as alternates, or be deleted.

## Editing content — two ways
1. Edit `content.json` directly on GitHub and commit.
2. Open `editor.html` in a browser, edit via forms, download the new `content.json`, upload it here.
One edit updates all four versions.

## People photos
Each person has a `photo` field (URL or filename). Paste an official UTS headshot there;
initials show until you do. Put image files in the repo and reference them by filename
(e.g. `"photo": "people/avinash.jpg"`).

## Accessibility
All four versions meet WCAG 2.2 Level AA for text contrast (verified), with skip link,
keyboard focus styles, ARIA on nav/filters, and reduced-motion support.

## Deploy on GitHub Pages
1. Push files to a repo (or a subfolder of thinknew.github.io).
2. Settings → Pages → Source: main branch, root.
3. Live at https://<user>.github.io/<repo>/

Note: view through a server (or GitHub Pages), not by double-clicking — browsers block
content.json loading on file:// URLs. The page falls back to a built-in copy in that case.

## Contact form — how email works
GitHub Pages is static, so the form can reach you two ways:
- **Default (no setup):** submitting opens the visitor's email app with the message pre-filled to the lab email. Works immediately.
- **In-page sending (recommended):** create a free form at https://formspree.io, verify your email, and paste the form's ID into `contact.formspreeId` in content.json (or the Contact panel in editor.html). Messages then arrive in your inbox without the visitor leaving the page.

The Contact section also shows the UTS Tech Lab address and an embedded map.

## Research themes
The six research themes render from `content.json` → `themes`. Edit them in editor.html (Research themes panel).
