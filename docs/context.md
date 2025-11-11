# Manga Collection – Context Log

This document is the single place to capture enduring context about the Manga Collection monorepo so future iterations always have the same mental model.

## Product vision
- Build a personal manga bookshelf where readers can track owned volumes, surface the next volumes to read, and plan future purchases.
- Initial milestone: searchable catalogue UI that highlights “up next” chapters/volumes with quick links to buying options.
- Second milestone: add the chance to create from the Manga title the list of volumes up today with images scraping wikipedia and other source for images. Need to understand how can we edit it for each title.
- Third milestone: add prices, support multi-lang, manual scraping for new prices and availability.
- Fourth milestone: anime support list


## Architecture snapshot
- Application built with TanStack Start (React 19 + TanStack Router/Query) - Shadcn UI - it will be deployed to vercel.

## UX principles
1. Shelf-first: show the reader’s current series/volume status before generic discovery.
2. Low-friction search: keyboard-friendly, instant feedback, offline hints when metadata missing.
3. Buying assist, not store: surface links and price info but never handle payments directly.

## Pending questions
- Source(s) for manga metadata (public API vs. self-managed catalogue).
- How to persist personal collection (local-first vs. hosted backend).
- Monetization, if any, and whether multiple users are in scope.
- Scrape web for images and volumes info
- Update scraped volumes infos

Update this log whenever a new decision lands (APIs picked, design tokens, naming conventions, etc.). Think of it as the living “memory palace” for the project.***
