# Quick Sand Mechanical — Project Context

Working doc for the Quick Sand Mechanical website + online presence.
Last updated: 2026-06-04.

## The business

- **Name:** Quick Sand Mechanical ("Quick Sand" is a play on the family surname, Sand)
- **Owner / tradesman:** Jon Sand — Red Seal certified plumber, in the trade since 2001,
  insured & bonded. Strong on the tools, not a fan of admin/marketing.
- **Driving the web/marketing side:** Ben Sand (Jon's brother).
- **Story:** Years of commercial plumbing in Alberta; recently moved to Canal Flats, BC.
  Currently contracts for a commercial outfit but wants to grow independent
  **residential + handyman** work.
- **Service area:** Canal Flats + Invermere (Columbia Valley, BC).
- **Contact:** (403) 397-4954 · sand.e.jon@gmail.com

## The website

- **Live:** https://ben-sand.github.io/quick-sand-mechanical/
- **Repo:** https://github.com/ben-sand/quick-sand-mechanical (public)
- **Local folder:** `~/Library/CloudStorage/Dropbox/QuickSandPlumbing`
  (folder name predates the "Mechanical" business name — harmless)
- **Stack:** one self-contained `index.html`, no build step, hosted free on
  GitHub Pages (main branch, root). Navy + amber palette, Oswald headings,
  mobile-first with a sticky click-to-call bar. SEO + Open Graph + LocalBusiness
  structured data baked in.

### To update the site

```bash
cd ~/Library/CloudStorage/Dropbox/QuickSandPlumbing
# edit index.html
git add -A && git commit -m "Update site" && git push
```

GitHub Pages redeploys automatically in ~1 minute.

## Important constraints / decisions

- **No gas-fitting services on the site (yet).** Jon's Alberta gas-fitter ticket does
  NOT transfer to BC — he must challenge the BC exam first. Re-add gas services
  (hero, services grid, trust badges, SEO) once he's certified in BC.
- **Logo:** concepts exist (gold hourglass + "Quick Sand MECHANICAL", made in ownr.co)
  but only as phone screenshots — kept OUT of the repo (see `.gitignore`) until a
  clean export exists. Plan: add real logo to header + rebuild the hourglass as an SVG.
- **Photos:** only one portrait of Jon so far (`pics/IMG_8446.jpeg`). Need real job
  shots (clean installs, before/after). Marked placeholder in the About section.

## Next steps (priority order)

1. **Google Business Profile** — the #1 lead driver for a local trade (Google Maps +
   "plumber near me"). Free. **Jon needs to do this himself / be directly involved**
   (verification is tied to him and the business). Ben to coordinate. Link the website
   once it's set up.
2. **Real job photos** — waiting on Jon to send 5–6. Wire them into About/services.
3. **Logo** — once Jon exports a clean version from ownr.co.
4. **Custom domain** (optional, ~$12/yr, e.g. quicksandmechanical.ca) — more pro, helps GBP.
5. **Gas services** — re-add after Jon challenges the BC gas exam.

## Status as of 2026-06-04

Site is built and live. Gas content removed, Red Seal featured, Jon's photo in place.
Repo created and pushed, Pages enabled and verified loading. Waiting on Jon for
photos and for him to drive the Google Business Profile setup.
