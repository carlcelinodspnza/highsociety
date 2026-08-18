# High Society — static site preview

A 17-page static site for **High Society**, a multi-location Michigan adult-use (21+) cannabis
retailer with eight neighborhood stores. The site competes on service, everyday deals and the
**Join The Society** loyalty programme; ordering is delegated to per-location Jane storefronts.

**Live preview:** https://carlcelinodspnza.github.io/highsociety/

## ⚠ Unfinished preview of a real business — not the official site

This is a **work-in-progress client preview**, not High Society's live website, and it is served
`noindex, nofollow` with `Disallow: /`. Do not treat anything here as authoritative store
information — hours, payment methods and contact routing are not yet confirmed by the owner.

Unlike a demo build, this site is **`proofStrategy: real-only`**. Nothing is fabricated:

- **No invented reviews, ratings, awards or metrics.** The About page states in-page that customer
  reviews are added "word for word once the owner supplies them, never paraphrased and never
  invented" — the review slots are deliberately empty rather than filled with placeholder praise.
- **Per-store payment details are openly marked** as awaiting owner confirmation, on each of the
  eight location pages.
- **The contact form is front-end only.** It is not wired to a support inbox, and the page says so.
- **No health or medical benefit claims** — the build is written to Michigan CRA constraints, and
  the banned-vocabulary gate blocks unverifiable superlatives (`best`, `#1`, `largest`, `cheapest`).

## Pages

| Group | Pages |
|---|---|
| Core | `index` · `about` · `deals` · `loyalty` · `careers` · `contact` |
| Locations | `dispensary-locations` hub + `big-rapids` · `birch-run` · `charlotte` · `east-lansing` · `lenox` · `mount-pleasant` · `new-buffalo` · `saline` |
| Legal | `privacy` · `terms` |

## Design system

- `_design/highsociety-tokens.css` — design tokens (accent `#BF3025`, ink `#000`, surface `#fff`)
- `_design/highsociety-chrome.css` — header, nav, footer
- `_design/highsociety-structural.css` — layout primitives + page-type components

Type is Bricolage Grotesque (display) + Hanken Grotesk (body). Photography under `assets/gen-*.jpg`
is AI-generated placeholder imagery standing in for commissioned store photography; `hs-banner_logo`
and `hs-Location_Card_big` are client-supplied brand assets.

## Provenance

Built with the `/client-site-build` pipeline from a `/client-site-prep` handoff. All eleven approval
gates (brand card, chrome, foundation, copy, the six page-type templates, bulk) were owner-approved
before promotion.

This repository is the flattened deploy copy: the 17 promoted pages, the 3 referenced stylesheets and
the 9 referenced assets. Build-system artefacts (tournament concepts, copy decks, briefs, receipts,
approvals) are not published here, and neither are 16 unreferenced client-owned image files that no
page loads.

Two corrections were applied to this deploy copy. Every page shipped an **empty** meta description
even though all 17 had one authored — `build.mjs` maps the META key `description` to `desc` only in
its attribute-form branch, never in its JSON branch, so the authored values were silently dropped;
they are restored here verbatim from each fragment's own META comment. The bundled `sitemap.xml` also
pointed at a preview URL that was never created, and has been regenerated for this one. Both issues
remain present upstream in the source build tree.
