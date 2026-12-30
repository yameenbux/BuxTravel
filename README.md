# Bux Travel — buxtravel.co.uk

Production website for a licensed PSV minibus operator in Bolton, UK.
Twenty-one static pages, no framework, no build step, no `package.json`.
Push to the root of `main` and GitHub Pages deploys it.

The interesting part is not the HTML. It is the **four CI checkers that enforce
invariants which otherwise fail silently** — a stale cache-bust hash, a sitemap
date Google learns to distrust, structured-data markup that disagrees with the
page a human reads, and a booking form that looks fine while swallowing
enquiries. Every one of those shipped broken at least once before it was
automated. Each section below says which incident caused it.

---

## At a glance

| | |
|---|---|
| **Stack** | Hand-written HTML5, CSS custom properties, vanilla ES5-compatible JS |
| **Pages** | 21 (`ls *.html`) — 19 indexable, 2 `noindex` |
| **Dependencies at runtime** | None. Two Google Fonts, one analytics beacon |
| **Build step** | None. The deployed artifact is the committed HTML |
| **Dev tooling** | 5 Node scripts in `tools/`, zero installed dependencies by default |
| **CI** | `.github/workflows/stamp.yml` — 4 invariant checks, 2 auto-repairing |
| **Hosting** | GitHub Pages, custom domain via `CNAME` |
| **Analytics** | Cloudflare Web Analytics (cookieless, no banner) |
| **Home page weight** | 344 KB at 390px @1x, down from 1,118 KB |
| **Home page LCP** | 2.76 s cold cache, 0.27 s warm — [see method](#measured-performance) |
| **Home page CLS** | 0.0049 (was 0.0976 before the rotator fix) |

## Contents

- [Commit and deploy lifecycle](#commit-and-deploy-lifecycle) — the main diagram
- [The four checkers](#the-four-checkers)
- [Design system](#design-system)
- [JavaScript](#javascript)
- [The quote form](#the-quote-form) — dual-route sequence diagram
- [Asset versioning](#asset-versioning)
- [The FAQ, twice over](#the-faq-twice-over)
- [The sitemap](#the-sitemap) — `lastmod` derivation diagram
- [Photographs](#photographs)
- [Quotations and invoices](#quotations-and-invoices)
- [The coverage map](#the-coverage-map)
- [Reviews](#reviews)
- [Accessibility and motion](#accessibility-and-motion)
- [Measured performance](#measured-performance)
- [Analytics](#analytics)
- [Repository layout](#repository-layout)
- [Known gaps](#known-gaps)

---

## Commit and deploy lifecycle

Commits reach this repository from a local checkout, from GitHub's web editor,
and from agent sessions. A local git hook therefore cannot be the enforcement
point — it can only ever be an early warning. CI is the backstop.

Note the deliberate asymmetry: **a pull request is only told what is wrong, a
push to `main` is repaired.** Rewriting someone's branch from CI is a surprise;
failing the check tells them what to run.

```mermaid
flowchart TD
    A["Edit pages, CSS or assets"] --> B{"Commit arrives from"}
    B -->|"local checkout,<br/>hook installed"| C["pre-commit:<br/>stamp + sitemap,<br/>re-stages only<br/>already-staged pages"]
    B -->|"web editor or<br/>agent session"| D["no local hook runs"]
    C --> E["push"]
    D --> E

    E --> F{"ref"}
    F -->|"pull request"| G["CI — report only"]
    F -->|"push to main"| H["CI — report, then repair"]

    G --> GC["stamp --check<br/>sitemap --check<br/>faq --check<br/>form --check"]
    GC --> GR{"all pass?"}
    GR -->|"no"| X["red check,<br/>merge blocked"]
    GR -->|"yes"| Y["mergeable"]

    H --> HC["faq --check + form --check<br/>never auto-fixed: only a human<br/>knows which copy is right"]
    HC --> HS["stamp.mjs rewrites ?v= hashes"]
    HS --> HM["sitemap.mjs rewrites lastmod"]
    HM --> HD{"working tree dirty?"}
    HD -->|"yes"| HB["bot commit, [skip ci]"]
    HD -->|"no"| HN["nothing to commit"]
    HB --> Z["GitHub Pages serves root of main"]
    HN --> Z
```

Two details in the workflow are load-bearing:

- **`fetch-depth: 0` is required, not a nicety.** `tools/sitemap.mjs` reads each
  page's last commit date; a shallow clone has one commit, so every page would
  date to the tip. The script refuses to run on a shallow clone rather than
  write 19 wrong dates — so removing this turns the build red rather than
  corrupting the sitemap, but it does turn it red.
- **The bot commit cannot loop.** A push made with `GITHUB_TOKEN` does not
  trigger further workflow runs; that is GitHub's own recursion guard. The
  `[skip ci]` marker is belt and braces.

Install the optional local hook to catch the two repairable problems a few
minutes earlier:

```sh
git config core.hooksPath .githooks
git commit --no-verify     # skip it once
```

## The four checkers

Each one exists because the failure it catches is **invisible on the rendered
page**. That is the selection criterion: if a human would notice, it is not in
here.

| Tool | Guards against | `--check` | Auto-fix |
|---|---|---|---|
| `tools/stamp.mjs` | Stale `?v=` content hash → returning visitors served cached old CSS | ✅ | ✅ on `main` |
| `tools/sitemap.mjs` | `lastmod` that does not match the page's real last change; page on disk missing from `sitemap.xml`, or listed and absent | ✅ | ✅ on `main` |
| `tools/faq.mjs` | Visible `<details>` FAQ disagreeing with the `FAQPage` JSON-LD | ✅ | ❌ by design |
| `tools/form.mjs` | 7 structural properties of the booking form (below) | ✅ | ❌ by design |

`faq.mjs` and `form.mjs` never edit. Only a person knows which of two disagreeing
copies is the correct one, and a checker that guesses would launder a content
error into a committed fact.

Run them all:

```sh
for t in stamp sitemap faq form; do node tools/$t.mjs --check; done
```

### What `form.mjs` asserts

The booking form is the only place a stranger can reach the business, and every
way it breaks is silent: the page looks right, the customer believes they got
through, nothing arrives.

```
ok    trap id="q-hp2" label="Do not fill this in" — no autofill magnets
ok    trap gates all 1 logQuietly call(s)
ok    WhatsApp route reaches window.open unconditionally
ok    no false-reassurance message
ok    email button authored hidden
ok    email route configured
ok    9 required fields all present
```

The first line is the scar. The honeypot was originally `#q-company` — and
browsers helpfully autofilled it with the visitor's company name, so the trap
fired on legitimate enquiries and suppressed them silently. That cost an unknown
number of leads over several months. The checker now asserts the trap's `id` and
`label` contain no token a browser treats as an autofill magnet.

## Design system

| Token | Hex | Use |
|---|---|---|
| `--ink` | `#101418` | Body text, dark buttons |
| `--paper` | `#FFFFFF` | Page background |
| `--card` | `#F6F6F4` | Cards, form fields |
| `--line` | `#E2E2DE` | Borders on paper |
| `--muted` | `#5A6068` | Secondary text, map dots |
| `--champ` | `#C9B79A` | Accent on dark |
| `--champ-bright` | `#DFCBA8` | Highlights, selected states |
| `--champ-deep` | `#8A7346` | Accent on paper |
| `--band` | `#101418` | Dark section bands |
| `--band-deep` | `#080B0E` | Deepest bands, footer |

Type: **Archivo** (headings, nav, numerals) + **Barlow** (body). No serif is
defined anywhere, on purpose. Archivo is loaded as a variable font
(`wght@100..900`) because the nav animates its weight per letter — the static
cuts cannot interpolate.

### Facts duplicated across pages

WhatsApp number `447729247248` and email `bookings@buxtravel.co.uk` appear on all
21 pages. Find and replace in all of them if either changes.

**Payment terms appear in four places and must agree:** the payment FAQ and the
deposit FAQ on `index.html`, the account question on
`corporate-minibus-hire-bolton.html`, section 3 of `terms.html`, and the default
note in `documents/`. A deposit is taken on a first booking with a new customer;
after that, one-off trips settle before or on the day, and account work is
invoiced monthly. `tools/faq.mjs` catches the FAQ half of that drifting; the
other two need a human.

`bookings@` is the only public address, including in the privacy policy's
data-controller block and the complaints contact in the booking terms. That is
deliberate: a sole trader's monitored inbox is the right destination for a
subject access request, and routing legal contact to a second address nobody
watches is worse than having one.

## JavaScript

Five files, all vanilla, all optional. Every one is progressive enhancement: if
it fails to load, the page underneath still works.

| File | Does |
|---|---|
| `assets/reveal.js` | Scroll-entry animations on the service pages |
| `assets/datepicker.js` | Date of travel — trigger button + calendar popover |
| `assets/timepicker.js` | Pick-up time — trigger button + hour/minute popover |
| `assets/navtype.js` | Per-letter weight ripple on the nav |
| `assets/fan.js` | The services card fan |

`index.html` carries its own inline script for the reviews wall, the hero
rotator, the scroll-spy and the quote form, rather than loading `reveal.js`.

**The pickers hide their native input** behind a class the script adds
(`.pick-native`). With JavaScript off, the ordinary `<input type="date">` and
`<input type="time">` are visible and fully working. The native input is always
the source of truth — the WhatsApp handoff reads it, not the trigger.

## The quote form

Two routes out of one form, in `index.html`'s inline script.

**WhatsApp is primary**, because it is the route that gets answered while the
operator is driving, which is what makes the site's "price back within 30
minutes" true. **Email is secondary**, for the school and corporate bookers who
are on a work laptop, often cannot use WhatsApp there, and need something in
writing for a purchase order. That is the most repeatable work on the list, and
WhatsApp-only was a barrier in front of it.

```mermaid
sequenceDiagram
    autonumber
    participant V as Visitor
    participant P as index.html inline JS
    participant W as WhatsApp
    participant F as Web3Forms
    participant I as bookings@ inbox

    V->>P: submit
    P->>P: honeypot #q-hp2 filled?
    Note over P: if filled, both routes<br/>stop silently
    P->>P: mint ref BX-Q-{ddmm}{4 digits}

    alt WhatsApp — primary
        P->>W: window.open, called synchronously
        Note over P,W: must precede any await, or the<br/>browser blocks it as an unrequested popup
        P--)F: fire-and-forget log,<br/>keepalive, route "whatsapp"
        Note over P: a logging failure is never shown —<br/>WhatsApp already worked
    else Email — secondary
        P->>F: POST payload, route "email"
        F->>I: deliver
    end
```

Every submission mints a reference (`BX-Q-<ddmm><4 digits>`) that goes into the
WhatsApp message, the logged record and the acknowledgement email, so an email
can be matched to a WhatsApp thread when both arrive from the same person a
minute apart.

### The two details that break quietly

- **`window.open` is called synchronously**, before any promise callback. Move
  it after an `await` and the browser treats it as an unrequested popup and
  blocks it. `tools/form.mjs` asserts the ordering.
- **The log is fire-and-forget**, with `keepalive` so it survives the browser
  being backgrounded when WhatsApp takes over — which on a phone is the normal
  case. Without the log, an enquiry that died at the handoff (WhatsApp not
  installed, tab blocked, second thoughts) was a lead nobody ever knew existed.

### The email endpoint

```js
var FORM_ENDPOINT = 'https://api.web3forms.com/submit';   // in index.html
var EXTRA = { /* provider fields, e.g. access_key */ };
```

GitHub Pages cannot send mail, so the email route posts somewhere that can.
**While `FORM_ENDPOINT` is empty the email button stays hidden**, and the
section's intro copy describes the WhatsApp route only. A button that silently
swallows an enquiry is worse than no button.

Web3Forms is a third-party processor and is named as one in the privacy policy
(`privacy.html`, the form-provider bullet and the international-transfer
paragraph). **If you change provider, change that disclosure in the same
commit.** `one-com/quote-handler.php` remains in the repo as the alternative:
`bookings@buxtravel.co.uk` is hosted by one.com, so mail sent from one.com is
already an authorised sender for the domain — no SPF/DKIM work and no
third-party processor to name. It needs a one.com plan with PHP hosting, not
just email. Any endpoint accepting a JSON POST will work; the site is not tied
to either choice.

## Asset versioning

Every asset URL carries a content hash: `site.css?v=5ffc4743`. There is still no
build step — the deployed artifact is the committed HTML — but the hashes are no
longer maintained by hand.

```sh
node tools/stamp.mjs           # rewrite any stale hashes
node tools/stamp.mjs --check   # report and exit 1, change nothing
```

It is idempotent, and it stamps **every relative `src=` and `href=`** pointing at
`assets/` — stylesheets, scripts, photographs and favicons alike, plus `srcset`.

### Why this is automated

A hand-stamped hash goes stale **silently.** The page looks correct to whoever
shipped it and serves a cached old stylesheet to everyone who has visited before.
It bit this repo twice: once when two branches both touched `site.css` and every
page conflicted on the stamp line, and once when two new pages shipped pointing
at a hash that no longer existed. A local hook alone would not have caught
either, because commits arrive from the web editor and agent sessions as well as
from a checkout — hence the CI backstop.

This only busts the *assets*. It cannot help if a browser is holding a stale
`index.html`, because that copy still points at the old hashes.

### Three standing exceptions

- **Absolute URLs are not stamped, deliberately.** `bux-travel-logo-dark.jpg`
  appears as an absolute URL in `og:image` and in the JSON-LD `logo`/`image`.
  Those are canonical identifiers that social scrapers and Google store and match
  on; a query string rotating whenever an unrelated file changes is more likely
  to confuse them than to solve a caching problem. Replace the logo by giving it
  a new filename, not by overwriting it. The stamper lists these on every run so
  the exception stays visible.
- **`bux-travel-mark-email.png` and `bux-travel-lockup-email.png`** exist only for
  the email signature and are hotlinked by every message ever sent with it.
  **Never rename, move or delete them.** See `email/README.md`.
- **`srcset` needed explicit support.** It is a comma-separated list, so the
  leading-quote trick that keeps the stamper off absolute URLs does not work past
  the first entry. Until it was taught to read them, all 23 WebP files would have
  been served with no cache-busting at all.

### If you change `tools/stamp.mjs`

It rewrites 21 files with a regex, so it carries a structural guard: after each
rewrite it compares the counts of `"`, `<` and `>` and refuses to write if they
moved, because the only legitimate change is inserting `?v=<hash>` inside an
attribute value. That guard exists because an earlier version swallowed the
closing quote of every `href` and produced 21 pages of malformed HTML that still
*looked* right in a grep. **Do not remove it.**

## The FAQ, twice over

Every page with an FAQ carries the same questions **twice**: once as the
`<details>` blocks a person reads, and once inside the `FAQPage` JSON-LD that
Google reads. They must say the same thing.

```sh
node tools/faq.mjs           # report
node tools/faq.mjs --check   # report and exit 1 on any mismatch
```

This is not tidiness. Google's structured data policy requires `FAQPage` content
to be present and visible on the page — markup saying something the reader cannot
see is ineligible at best. And the failure is **completely silent**: the page
looks right, the JSON validates, and the two simply disagree.

The checker was written while adding the deposit question and immediately found
a pre-existing mismatch: the 16-seater luggage answer had its closing sentence in
the visible text and not in the schema. Nobody would have found that by eye.

## The sitemap

`sitemap.xml` lists the 19 indexable pages. `404.html` and `review.html` are
deliberately absent — both are `noindex`, and each is reached by a direct hop
(a server rewrite, a printed QR code) rather than by a URL worth crawling.

```sh
node tools/sitemap.mjs           # write the dates
node tools/sitemap.mjs --check   # report and exit 1, change nothing
```

The `<lastmod>` dates are **generated, never typed.** The date for a page is the
commit date of the last commit that *meaningfully* changed it; a page with
uncommitted edits is dated today, because it is about to be committed.

### "Meaningfully" is load-bearing

`tools/stamp.mjs` rewrites the `?v=` hash on all 21 pages whenever `site.css`
changes. A naive "last commit that touched this file" therefore reports every
page as modified every time the stylesheet moves a pixel — and a sitemap claiming
all 19 pages changed today, every time, is precisely how Google learns to
distrust the field.

```mermaid
flowchart LR
    A["page.html"] --> B["walk its git history,<br/>newest first"]
    B --> C["strip every ?v= hash<br/>from both revisions"]
    C --> D{"content still<br/>differs?"}
    D -->|"no — cache-bust only"| B
    D -->|"yes"| E["that commit's date<br/>becomes lastmod"]
```

Two invariants follow, and **neither is currently covered by an automated test** —
see [Known gaps](#known-gaps). Verify by hand if you touch this logic: a
stamp-only edit must not move the date, and a real edit must.

A hand-written `lastmod` is **worse than no `lastmod` at all.** Google ignores the
field wholesale on sitemaps where it proves untrustworthy, so 19 dates maintained
by hand buy nothing and cost the field's credibility. Same reasoning that
automated the asset hashes, same failure mode.

`lastmod` is only a crawl hint and never a ranking factor. It was added because
this site has a crawl problem — pages live and linked for two weeks and still not
indexed — and a crawl hint is the cheapest honest thing to send.

**It also checks the sitemap against the pages on disk, both ways**, and fails if
they disagree: a page that exists but is not listed would never be crawled, and a
listed page that does not exist hands Google a 404. Both are silent otherwise,
which is why they exit 1 rather than warn.

### If you change `tools/sitemap.mjs`

Same structural guard as the stamper: after the rewrite it compares the `<loc>`
count and refuses to write if it moved, because the only legitimate change is
inserting or replacing a `<lastmod>`. **Do not remove it.**

One trap, already hit once: do **not** read modified files out of
`git status --porcelain`. Its two-column status field is positional, and trimming
the output strips the leading space of the first line — so a fixed-width slice
then cuts one character too many and yields `ndex.html`, silently dating a
modified page as unmodified. The script uses `git diff --name-only HEAD` and
`git ls-files --others`, which emit bare paths with nothing to mis-slice.

## Photographs

Seven photographs on the homepage, each `position: absolute; inset: 0` with
`object-fit: cover` inside its card. They used to ship as full-size JPEGs — 945 KB,
the same bytes to a 390px phone as to a 1440px desktop, with the hero alone at
402 KB. The browser was downloading four to sixteen times the pixels it could
ever paint.

Each now has a WebP ladder beside it, generated:

```sh
npm i sharp
node tools/images.mjs           # write any missing sizes
node tools/images.mjs --force   # rewrite everything
```

`sharp` is **not** a dependency of this site — there is still no build step and no
`package.json`. Install it when you add or replace a photograph, run the script,
commit what it writes, and forget about it again. Same arrangement as
`dotted-map` for the coverage map.

| Viewport | Total page | Was |
|---|---|---|
| 390px @1x | 344 KB | 1,118 KB |
| 390px @2x | 523 KB | 1,118 KB |
| 768px @2x | 765 KB | 1,118 KB |
| 1440px @1x | 568 KB | 1,118 KB |

**The originals stay exactly where they are** and remain the `<img src>`. Nothing
was deleted and nothing re-encoded in place, so the fallback for anything that
cannot read WebP is the same file it was always served.

### The widths are measured, not guessed

They come from rendering the page at 390, 768 and 1440 CSS pixels and reading
each image's actual box, then allowing for a 2× display:

- **hero** — full-bleed, `sizes="100vw"`, ladder 640/960/1280/1600/1920. The 1600
  step exists because a 1440px desktop renders the hero 1555px wide, so without
  it the commonest desktop width jumps to the 1920 file for 65 KB of nothing.
- **cards** — never render wider than ~588 CSS px, ladder 400/800/1200,
  `sizes="(max-width: 900px) 82vw, 25vw"`. The 900px and 82vw are not arbitrary:
  they are the breakpoint and the card width of the phone carousel in `site.css`.
  **If you change either, change both**, or the browser picks the wrong file and
  you will not notice, because the wrong file still looks correct.

### One more thing that would quietly break

`picture { display: contents; }` is in `site.css` on purpose. A `<picture>` is a
real element; with all seven images absolutely positioned it happens to be
harmless today, but the first photograph laid out normally would find an
unexpected inline box between it and its container. `display: contents` removes
the box entirely.

## Quotations and invoices

`documents/` holds one template that renders quotations, invoices and receipts,
plus the renderer and a tracked counter file. See `documents/README.md`.

The renderer carries a **hard page-height guard**: it refuses to emit a PDF whose
content overflows the sheet, rather than silently cropping a figure off the
bottom of an invoice. It has fired in anger several times, which is the point.

Job files carry customer names and addresses, so `documents/jobs/` and
`documents/out/` are gitignored — **this repository is public.** `counters.json`
is tracked and holds integers only.

## The coverage map

`assets/uk-dots.svg` is 1,824 circles, generated offline — not drawn by hand and
not fetched at runtime. To change the shape or resolution you need Node and
`dotted-map`:

```sh
npm i dotted-map
```

Generate the grid with `{ height: 78, grid: 'diagonal', countries: ['GBR'] }`, and
read city coordinates back out with `addPin()` + `getPoints()` so the arc
endpoints land on real dots. The arcs and their stagger live inline in
`index.html`; the `viewBox` must match the generated SVG exactly, or the two
layers drift apart.

**The thirty arc endpoints are unlabelled on purpose.** A written list of
destinations used to run underneath the map. It was removed to bring the section
down to the height of the fleet section above it — an explicit call: the names
went so the map could stay legible.

If those city names are ever wanted back for search — they are the terms people
actually type — put them back as **visible** text. Do not hide them behind
`sr-only` or `display: none` to reclaim the height: a block of city names visible
only to crawlers is textbook hidden-text keyword stuffing, and the penalty is
worse than the ranking it buys.

## Reviews

The 15 reviews in `index.html` are **real, from the Google profile, and
reproduced verbatim.** They are not placeholders. The only edits are
typographical and are listed in a comment on the array itself.

Thirteen carry written text and are quoted. Two are a star rating with no written
review: they belong in the array as a record, but there is nothing to display.

**There is deliberately no `aggregateRating` in the JSON-LD.** There was one,
carrying `5.0` and a hardcoded `reviewCount`. It was removed for two reasons.
Google does not use self-serving review markup — an entity rating its own reviews
of itself is not eligible for rich results — so it was earning nothing. And it
duplicated `TOTAL_REVIEWS`, putting the same number in two places that had to be
updated together and would not have been. The reviews stay as visible page
content, which is where they do their actual work: they convince people. **Do not
add the block back expecting stars in the search results.**

`TOTAL_REVIEWS` is the single place the profile total lives, and it is **not**
derived from the array — see the comment on it. Update it when the profile total
changes.

To add a review, paste it into the `REVIEWS` array at the top of the inline
script with the reviewer's name and journey type. The section counts what it
finds and renders itself. Reviewers are shown as initials, never as a photo —
attaching a stock headshot to a real named customer would be a fabrication.

## Accessibility and motion

Everything animated is behind `prefers-reduced-motion`. The rule applied
throughout: **motion is withheld, information never is.** Under reduced motion the
review wall stops and shows every review in a static grid, the services fan
becomes a plain readable grid, and the coverage map draws complete and
immediately.

Durations come from three tokens and nothing is timed outside them:

| Token | Value | Use |
|---|---|---|
| `--d-1` | 200ms | Colour, small icon shifts |
| `--d-2` | 240ms | Borders, backgrounds, lifts |
| `--d-3` | 300ms | Reveals, panels, card transforms |

`--ease` is `cubic-bezier(0.23, 1, 0.32, 1)`. It never passes 1, so nothing
overshoots and nothing bounces back. **If you add a transition, use a token and
use `--ease`.** A spring curve was tried on the services fan and removed: it
overshot to 1.13 and took 520ms, which read as a wobble next to everything else
on the page.

Four things are deliberately off that scale, because they are narrative rather
than feedback: the coverage map draw, the home-marker pulse, the ambient sweep on
the primary button, and the review marquee. Clamping a 40s marquee to 300ms would
be nonsense.

**Scroll-reveal has a `<noscript>` guard in every page's `<head>`.** `.rev-in`
starts at `opacity: 0` and is revealed by script; with script off, nothing would
ever reveal it and the masthead would be invisible. The guard sets it back to
visible. If you add a page with `.rev-in`, copy the guard too.

Scroll-reveal is applied to mastheads, section heads and card grids. It is
deliberately **not** applied to the body prose in `privacy.html` and `terms.html`
— hiding paragraphs of legal text until they scroll into view helps nobody
reading a policy.

### The hero rotator and CLS

The hero headline cycles five phrases. On narrow viewports the longest phrase
re-wrapped the `<h1>` from three lines to four, moving everything below it — a
layout shift every 2.9 seconds, forever.

Diagnosis took three attempts. The JS-rendered reviews were the first guess
(wrong — the shift was in the hero); the Google Fonts swap was the second (wrong —
fonts settled at ~2.3 s and the shift recurred at 4.0 s, 6.9 s and 9.8 s). A
control run with fonts blocked isolated it.

The fix reserves the headline's tallest state in the mobile breakpoint:

```css
.hero h1 { min-height: calc(4 * var(--lh-display) * 1em); }
```

Expressed in `em` and the line-height token rather than a pixel value per
breakpoint, because measured across 320–619px the tallest state is always four
lines — so it is scale-invariant.

Measured before and after on the live site, 3-run median, warm-up discarded:
**CLS 0.0976 → under 0.005**, and layout shifts over a 12-second window **9 → 1**.
`<h1>` horizontal swing is 0px at all nine widths from 320 to 1280.

> **Measure CLS as the maximum 1-second session window, not the running total.**
> Summing every shift over a page's life reported 0.287 here, which would have
> been a false failure — the same page scores 0.0976 measured correctly. Windows
> break on a gap over 1s or a duration over 5s.

## Measured performance

Numbers in this README are lab measurements, and the method matters more than the
figure. Reproduce with Chrome DevTools Protocol:

```js
Network.emulateNetworkConditions   // 1.6 Mbps down, 150 ms RTT
Emulation.setCPUThrottlingRate     // rate: 4
```

Four navigations, **first discarded as warm-up**, median of the remaining three.

| | Cold cache | Warm cache |
|---|---|---|
| LCP | 2,764 ms | 200–304 ms |
| FCP | 860 ms | — |
| TTFB | 166 ms | 1 ms |
| Transferred | 246 KB, 21 requests | 0 KB |

### Why both columns are here

**A single LCP number is close to meaningless without stating the cache state.**
An earlier measurement of this page reported ~1.05 s; re-measuring with a fresh
browser context per run gave 2.76 s, and reusing one context gave 0.27 s. The
earlier figure was measured against a partly warm cache and was optimistic.

The honest headline is the **cold** column, because that is a first-time visitor —
which, for a business acquiring customers from search, is most of them. At 2.76 s
that is Google's "needs improvement" band (Good is ≤ 2.5 s), so there is real work
left here, and the remaining cost is the hero photograph.

TTFB is measured through a proxied connection and is pessimistic; a UK visitor
hitting the GitHub Pages CDN directly will see better. Competitor pages measured
on the same rig for comparison came in at 2.1 s, 8.1 s and 20.6 s.

## Analytics

**Cloudflare Web Analytics** is installed on all 21 pages — a cookieless beacon
loaded from `static.cloudflareinsights.com`, disclosed in `privacy.html`.

It was chosen over Google Analytics because `privacy.html` states that no cookies
are set and nothing identifies the visitor, and GA4 would have contradicted a
published policy. Cloudflare sets no cookies, stores nothing on the device and
does not fingerprint, so there is **no consent banner and nothing to accept or
refuse.** Loading it does send the visitor's IP to Cloudflare, and the policy says
so rather than glossing it.

If the beacon is ever removed or replaced, `privacy.html` must change in the same
commit. A policy describing analytics that are not running is as wrong as one
omitting analytics that are.

## Repository layout

```
├── 21 × *.html                 pages (19 indexable, 404 + review noindex)
├── assets/                     61 files
│   ├── site.css                all styling, tokenised
│   ├── 5 × *.js                optional progressive enhancement
│   ├── 23 × *.webp             generated ladders (tools/images.mjs)
│   ├── *.jpg / *.png           originals + brand artwork
│   └── uk-dots.svg             1,824 circles, generated offline
├── tools/
│   ├── stamp.mjs               content-hash cache-busting      (auto-fix)
│   ├── sitemap.mjs             lastmod from git history        (auto-fix)
│   ├── faq.mjs                 visible FAQ ↔ FAQPage JSON-LD   (check only)
│   ├── form.mjs                7 booking-form invariants       (check only)
│   └── images.mjs              WebP ladder generation          (manual)
├── documents/                  quotation / invoice / receipt renderer
│   ├── render.mjs              one template, page-height guard
│   ├── template.html
│   └── counters.json           tracked; integers only
├── email/                      customer email templates + signature
├── one-com/                    alternative PHP form endpoint
├── .github/workflows/stamp.yml CI: 4 checks, 2 auto-repairing
├── .githooks/pre-commit        optional local early warning
├── CNAME  .nojekyll  robots.txt  sitemap.xml
└── CHECKLIST.md                pre-publish checks
```

## Known gaps

Recorded because an undocumented gap is indistinguishable from an unnoticed one.

| Gap | Why it matters | Cost to close |
|---|---|---|
| **No test suite.** The five tools in `tools/` have structural guards and `--check` modes, but nothing tests the tools themselves. The `lastmod` "meaningful change" logic is the most intricate code here and is verified only by hand | A refactor of `sitemap.mjs` could silently reintroduce the stamp-sensitivity bug the logic exists to avoid | A `node:test` file with two fixture commits would cover the important half |
| **Cold-cache LCP is 2.76 s** — Google's "needs improvement" band | This is what a first-time visitor from search experiences, which is most visitors | Hero photograph is the remaining weight; an AVIF step or a smaller LCP candidate |
| **No Google Search Console.** Indexing is inferred from `site:` queries | The site has a known crawl problem and there is no first-party data on it | One DNS TXT record |
| **Reviews are client-rendered.** Reviewer names are absent from the server HTML | Crawlers that do not execute JS see no review content | Server-render the array into the page at commit time |
| **`revCount` fallback is a hardcoded `10`** in the markup, overwritten to 15 by script | With JS off the page understates the review count | One-line fix; `TOTAL_REVIEWS` should be the only source |
| **Payment terms live in four places**, two of which no checker covers | They have drifted before | Extend `faq.mjs` to the terms and corporate pages |

## Unused assets, kept deliberately

Several files in `assets/` are referenced by no page — logo variants in multiple
formats, `brand-sheet.png`, `favicon-512.png`, and the photographs
`days-out-leisure.jpg`, `showcase-airport.jpg` and `sports-travel.jpg`. The logo
variants are source artwork and the photographs are usable stock for future
sections. **Delete only with the operator's say-so.**
