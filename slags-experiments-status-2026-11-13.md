---
project: Slags Experiments
slug: slags-experiments
date: 2026-11-13
---

# Slags Experiments — Status 2026-11-13

## One-liner
The sslagss.github.io/experiments homepage: a grid of cards linking to small AI-assisted prototypes (Vector Wars, Solscape, Type Lab, Synthlab, Scoville, Meridian GP, DayZ Field Card), each with a looping preview.

## Done since last report
- Homepage cards got video preview slots (fade in once playing, pause off-screen, off for reduced motion) and a generic placeholder clip
- Fixed: cards already in view never started animating when the page first loaded in a background tab
- Recorded real preview clips for all 8 cards: Vector Wars mini-boss kill, Solscape fly-to-Saturn, Type Lab Thermal sweep, Scoville Orbits→Giants morph, Meridian GP "The Move", Synthlab create/mutate, Track Companion corner hand-overs, DayZ original vignette rendered
- Built a frame-exact capture toolkit in `tools/capture/` (headless Chrome + macOS AVFoundation, no installs), with exact re-shoot commands per card in its README
- Speed pass, merged and live (PR #28): poster stills, phone-size clips (~2.9 MB vs ~9 MB per full phone scroll), data-saver/2G stay on posters, 3G gets small clips, hidden SVGs stop animating
- Confirmed GitHub Pages can host the videos directly (byte ranges supported, no LFS, files ≤1.7 MB); no Webflow hosting needed
- More vertical spacing, GitHub link removed, Track Companion card removed (app stays live at its URL) — committed on `home/spacing-cleanup` (73fc61f), not pushed

## Todos
- [ ] `quick` Push `home/spacing-cleanup` from GitHub Desktop and merge the PR into main
- [ ] `quick` Decide the 7-card last row (Meridian GP sits alone on tablet/desktop): span it full width or reorder
- [ ] `quick` Check the live homepage on an iPhone / Safari after the next deploy

## Next steps
1. After the spacing branch is live, hard-refresh the homepage and spot-check spacing on phone and desktop
2. If a clip is re-shot later, run `tools/capture/derive.sh <slug>` to rebuild its posters and phone clip before committing

## Watchouts
- Safari / iOS never tested (built-in browser is Chromium); Safari doesn't report connection speed, so iPhones pick clips by card size only
- The 7-card grid leaves an orphan card on the last row (tablet/desktop)
- Parallel sessions share this working tree and have switched branches mid-task; commit only your own paths and check `git branch --show-current` before committing
- Scoville card links to the Index (list) page, but its clip shows the Galaxy view
- Type Lab picks a random word whenever the mode changes; a re-shoot may not land on EXPERIMENT
- Meridian GP remembers its camera in localStorage; captures need `CLEAR_STORAGE=1` and an explicit Follow click
- The placeholder-clip fallback (card with neither clip nor poster) is untested since every card now has both
- GitHub Pages soft bandwidth limit is 100 GB/month; a full desktop scroll is ~9 MB of clips
- Old memory/README URL `sslagsvol.github.io/experiments` 404s; the live site is `sslagss.github.io/experiments`

## Backlog
- Remove the ~40 KB of inline SVG vignettes now that posters cover every card
- Self-host and subset the Google Fonts (Anton, DM Sans)
- Point the Scoville card straight at the Galaxy view
- On small screens, play only the card nearest the viewport centre
- Capture-toolkit scenario for Track Companion is kept in the README in case the card comes back

## Artifacts
| File | Role |
|---|---|
| `index.html` | The homepage (cards, preview loading logic) |
| `previews/` | Clips (`<slug>.mp4`, `-sm.mp4`), posters (`<slug>.jpg`, `-sm.jpg`), `placeholder.mp4` fallback |
| `tools/capture/README.md` | How to capture, cut and derive every card's preview, with exact commands |
| `tools/capture/cdp.mjs` | Frame-exact headless-Chrome driver (scout / take modes) |
| `tools/capture/virtual-time.mjs`, `page.mjs` | Virtual-time stepping for any rAF page; generic scenario |
| `tools/capture/{vector-wars,solscape,typelab,synthlab,svg-vignette}.mjs` | Per-card capture scenarios |
| `tools/capture/{cut.sh,encode.swift,derive.sh,derive.swift,montage.swift,testclip.swift}` | Encode loops, derive posters/phone clips, contact sheets, placeholder |
