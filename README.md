# UTS Human Augmentation Lab — website

Static site for GitHub Pages. No build step. Four design versions, one shared content file.

## Files
- `index=.html` — Academic / research entry page
- `content.json` — ALL editable content (text, people, projects, grants, facilities). Every version reads this.
- `editor.html` — form-based editor. Change content, download content.json, replace it in the repo.
- `eeg.json` — real EEG recording (1–40 Hz) that drives the hero waveform.

## Editing content — two ways
1. Edit `content.json` directly on GitHub and commit.
2. Open `editor.html` in a browser, edit via forms, download the new `content.json`, upload it here.
One edit updates all four versions.

## Contact form — how email works
- **Default (no setup):** submitting opens the visitor's email app with the message pre-filled to the lab email. Works immediately.

## Research themes
The six research themes render from `content.json` → `themes`. Edit them in editor.html (Research themes panel).
