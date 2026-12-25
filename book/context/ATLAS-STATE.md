# Atlas — Current State

The running state of the book's laboratory application. **Read before writing a chapter.
Update as the last step of writing a chapter.** Keep it under ~1,000 words; this file is
what makes Atlas continuous across sessions written months apart.

*Last updated after: Chapter 2.*

## What Atlas is

An incident-management interface. Users open a list of incidents, open one, read what is
known, and change its status. Written in TypeScript; React for the UI where a framework is
needed. Code samples in the book are kept small; the "companion repository" is referred to
but not reproduced.

## Current architecture (end of Chapter 2)

- **Single-page application, client-rendered.** Static HTML shell served from a CDN.
- **Files:** `index.html` (shell), `/assets/atlas.<hash>.css`, `/assets/atlas.<hash>.js`
  (~190 KB on the critical path; the detail route is a separate ~90 KB chunk), two
  self-hosted Inter files (regular, and `inter-600.woff2` for titles), one API.
- **Routes:** `/` (incident list) and `/incidents/:id` (detail: status panel, which
  fades in and no longer animates height; description; image attachments; timeline).
- **API:** `GET /api/incidents` returns a JSON array, now about 2,000 incidents, all
  fetched; `PATCH /api/incidents/:id` changes status. Attachments carry `url`, `width`,
  `height` (Ch. 2). Same origin, behind the CDN, server in Virginia. Responses `no-store`.
- **Caching:** assets content-hashed and `immutable` for a year; HTML shell `no-cache`.
- **Head of `index.html`:** preload of `/api/incidents`; preloads for both font files;
  font stylesheet non-render-blocking; one metric-adjusted local fallback face per weight.
- **List row (Ch. 2):** flex, 12 px padding, 8 px gaps: 56 px badge, title, 48 px time.
  Title: `flex: 1; min-width: 0; overflow-wrap: anywhere`, two-line `-webkit-line-clamp`,
  `min-height: 2lh`; rows ≈ 70 px, with `content-visibility: auto`. All rows are created.
- **Content:** a monitoring system writes many titles as one string, e.g.
  `java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available`.
- **Team:** two engineers. No rendering server. No service worker. No auth yet.

## Target environment for performance claims

A mid-range Android phone (360 × 740 CSS px) on 4G with 150 ms RTT, ~9,000 km from the
origin, cold cache. All numbers are illustrative and stated against this.
First paint ≈ 520 ms. Usable ≈ 2,580 ms (2,400 after Ch. 1; 2,700 with 2,000 rows; 2,580
after `content-visibility`). Requirement: usable ≤ 2,000 ms, not met. Critical path:
HTML → bundle transfer (~950 ms) → bundle execution (~450 ms) → render (~180 ms: ~160
creating 2,000 rows in script, ~20 style and layout).

Other environments measured in Chapter 1 (usable): localhost warm 180 ms; production
warm 450 ms; production cold 1,300 ms.

## Decisions on record

Numbering continues across chapters. Format: number, title, why, known weakness, revisit.

1. **Client-side rendering with a static HTML shell from a CDN.** Simplicity of deployment;
   one route and one API call do not justify a rendering server. Structural cost: interface
   appears only after bundle transfer + execution. *Revisit when routes multiply or an
   anonymous must-render-instantly route appears (Chapter 11).*
2. **Content-hashed immutable assets; `no-cache` HTML shell.** Weakness: every deploy
   cold-starts every CDN edge for the new hashes. *Revisit: deploy warming, Chapter 18.*
3. **Initial API request preloaded from the HTML.** Removed the API from the critical
   path with one line. Weakness: duplicates knowledge of the route's data dependency between
   shell and app; will drift. *Revisit: Chapter 7.*
4. **Fonts self-hosted and non-render-blocking with a system fallback.** After the
   Singapore incident. No third-party origin on the render-blocking path. Refined by Decision 8.
5. **Target performance environment is the distant 4G phone, cold cache.** Localhost
   measurements were found uninformative.
6. **Atlas assumes the data it fetches is the current state of the incident.** Inherited,
   unexamined. *Chapter 7 examines it.*
7. **Titles clamped to two lines in fixed-height rows; may break anywhere.** Hides the
   tail of a long title; prefixed properties. *Revisit Ch. 16 (titles as fields).*
8. **Every font face preloaded, each with a metric-adjusted fallback.** Preloads compete
   with the bundle. *Revisit Ch. 22.*
9. **Every image carries width and height from the API.** Old attachments sit in a
   guessed 16:9 box until backfilled. *Revisit Ch. 16.*
10. **Off-screen rows skipped with `content-visibility`; every row still created.**
    *Revisit Ch. 7, 9, 10.*
11. **Only `transform` and `opacity` animate; fade under reduced motion.** *Revisit Ch. 9.*

## Assumptions still standing (to be broken later)

- One user edits an incident at a time. (Ch. 7/8)
- The user is online. (Ch. 8)
- The browser is a recent Chrome on a laptop; the network is fast. (Partly broken in Ch. 1;
  device/browser diversity in Ch. 22)
- Every user may see every incident; there is one tenant. (Ch. 13)
- The list may be fetched and built in full. (Ch. 7/9/10)
- A title is one string. (Ch. 16)
- The deploy reaches everyone at once. (Ch. 18/21)
- Everyone reads English, left to right, in short words. (Ch. 22)
- The click handler is attached by the time the user can see the button. (Ch. 3/5/9)

## Incidents in Atlas's history

- **The Singapore blank page (Ch. 1).** Third-party font stylesheet on the render-blocking
  path, served from a European edge to Asia-Pacific resolvers; compounded by cold CDN
  edges after a deploy. Fixed by Decision 4. Blank-page time there now ≈ 700 ms.
- **The row wider than the phone (Ch. 2).** A machine-written title met a flex item's
  automatic minimum; the row ended at 468 px on a 360 px phone. Fixed with
  `min-width: 0` and `overflow-wrap: anywhere`.
- **The wrong incident (Ch. 2).** Only the regular face was preloaded; the semibold
  arrived ~700 ms after first render and the swap rewrapped titles. Rows moved 67 px
  (shift 0.08) under a thumb; a responder set the wrong incident to mitigated.
  Unreproducible on warm caches. Fixed by Decisions 7 and 8.

## Open threads

- Bundle still ~190 KB on the critical path; 2,000 ms target not met (≈ 2,580 ms).
- "Option C" (stream the shell before data) when a public status page arrives. (Ch. 11)
- Deploy warming of CDN edges not addressed. (Ch. 18)
