# Changelog

Newest first. Each entry with a restore tag can be undone with `git revert <tag>..<last commit>`.

## 2026-12-03: the fuller homepage is back, as an indexing test

Restore tag: `restore/2026-12-03-before-homepage-restore`

- The homepage is the version from 2026-10-31 just before the subtraction (`dd02709`): the "Build with AI" hero,
  both labs under "Learn to fix what AI builds", the goal cards, "New on the menu", the dictionary band, the tool
  sections and Term of the day. The header nav, the footer and Term of the day on `/dictionary` stay as they are.
- Why: Google showed four other pages through 2026-10-31 (`/ai-patterns`, `/dictionary/context-window`,
  `/blog/beginner-guide-to-ai`, `/blog/ai-agent-blanked-26-files`). From mid-November only the homepage appears,
  and on 2026-12-02 only the homepage was indexed. The subtraction (about 1,460 visible words down to 660, 24 link
  targets gone) is the largest change in that window. The November core update falls in it too, so this is a test.
- The lab section carries `id="labs"` for the nav. The meta description no longer says "nothing tracked" (the
  site runs Plausible) and now fits without being cut off.

## 2026-10-31: the homepage leads with the labs

Restore tag: `restore/2026-10-31-before-homepage-subtraction`

- The hero reads "Learn to fix what AI builds", and its buttons go to the recovery lab and the labs section.
  The opening "KB Cafe is a free AI knowledge base" sentence stays, because it is the entity fix.
- The homepage is now the hero, two labs, a short "Why these labs exist", three tools and a row of links.
  Removed from it, with every destination page kept: counts, goal cards, "New on the menu", dictionary band,
  featured tools, AI toolkit, lower search, AI Explained, Popular Tools, newsletter form and GitHub card.
- The newsletter form had no backend, so it is gone until one exists. The footer's "X, coming soon" icon is gone.
- Term of the day moved to `/dictionary`. The header nav is Labs, Tools, Learn, About, Study and Search.
- Six old links to the removed `/#menu` anchor now point at `/tools`. The homepage description no longer says
  "nothing tracked", which did not match the site's Plausible analytics.

## 2026-10-31: the second lab, a guard test that cannot fail

Restore tag: `restore/2026-10-31-before-second-lab`

- New post `/blog/the-test-that-could-never-fail` with a five-step browser lab: run a guard, plant a forbidden
  word, find the backspace character in the pattern, repair the word boundary, and confirm in both directions.
  Every result comes from a real regex. The incident and the reconstruction are labeled separately.
- The homepage features both labs side by side under "Learn to fix what AI builds", and the two labs link to
  each other.

## 2026-10-31: the first recovery lab

Restore tag: `restore/2026-10-31-before-homepage-repositioning`

- `/blog/ai-agent-blanked-26-files` gains a five-step browser lab on sample files, plus evidence labels,
  a correction, recovery steps and two tested guards (`570aac7`).
- The homepage features the lab under the hero, and its counts now say "30 AI tools" and "all 48 tools".
- The Prompt Simulator states beside the tool that it uses pattern matching, not a live model.
- The full lab was run on production at desktop and phone widths, including the destructive build,
  hash verification and reset: 44 checks passed, no JavaScript errors.
- Term of the day, dictionary descriptions and Article headlines keep their apostrophes and quotes,
  and term previews end at a sentence or word boundary. One shared helper, `site/src/data/plainText.js`,
  replaces the four copies that turned entities into spaces. Restore tag:
  `restore/2026-10-31-before-text-fix`.

## 2026-10-24: author byline and bio

Restore tag: `restore/2026-10-24-before-author-byline`

- Lessons, AI explainers and blog posts show "By Javier Paltro" and an "Updated" date, with
  Article/BlogPosting structured data naming the author (`2340a64`).
- /about has a "Who writes KB Cafe" section with the author's bio (`6c3fed6`).

## 2026-10-23: search indexing cleanup

Restore tags: `restore/2026-10-23-before-link-cleanup`, `restore/2026-10-23-before-noindex-plan`

- 123 short, utility or duplicate pages (dictionary entries, beginner chapters, pattern pages,
  general-purpose utilities, archives, site search) are `noindex, follow` and out of the sitemap,
  which now lists 123 URLs. All of them stay live (`329ce9b`).
- Footer reads "© 2026 KB Cafe"; the 404 page credits 1999 to the address.
- The StockTools build post was cut to the build story, with two links (`433ff19`).
- Legacy `/articles`, `/quality`, `/blogs.aspx`, `/network.aspx` and `/iBLOGthere4IM` URLs redirect to
  matching pages instead of the homepage (`ce4469e`).

## 2026-06 to 2026-09: launch and build-out

- Launched 2026-06-18: tools, reference lessons, Feeds, AI Explained, dictionary, beginner course,
  AI Patterns Library, blog, flashcards, legacy redirect map.
- 2026-08 to 09: entity fixes so search and AI engines read KB Cafe as a website, not a coffee shop.
