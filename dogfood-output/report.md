# Dogfood Report: OTTO (otto.de)

| Field | Value |
|-------|-------|
| **Date** | 2026-06-07 |
| **App URL** | https://www.otto.de |
| **Session** | otto-de |
| **Scope** | Full app — homepage, search, product, cart, navigation |

## Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 0 |
| Medium | 1 |
| Low | 4 |
| **Total** | **5** |

**Note on scope:** OTTO's transactional flows — product detail pages, login (`/customer-identity/login`), and checkout — are protected by Kasada bot-detection (KPSDK), which served blank challenge pages to the automated browser. Those flows could not be exercised and are excluded; the blank pages are *not* counted as defects since real users would not encounter them. All findings below come from the publicly reachable surface: homepage, search/autocomplete, search results & filters, category pages, wishlist, newsletter, and legal/footer pages.

**What worked well (verified, no defect):** autocomplete + keyboard arrow selection; sort-by-price; price-range filter correctly disabling apply on min&gt;max; newsletter email validation; empty-wishlist state; mega-menu flyout; 404 handling; reflected-input HTML escaping (no XSS); mobile responsive layout; live deal countdowns.

## Issues

<!-- Copy this block for each issue found. Interactive issues need video + step-by-step screenshots. Static issues (typos, visual glitches) only need a single screenshot -- set Repro Video to N/A. -->

### ISSUE-001: Gibberish search returns hundreds of unrelated products instead of a "no results" state

| Field | Value |
|-------|-------|
| **Severity** | low |
| **Category** | ux |
| **URL** | https://www.otto.de/suche/qxzwplkjvbn99/ |
| **Repro Video** | N/A (state visible on results-page load) |

**Description**

Searching for a string that matches no product at all (random characters) does not show a "no results found" empty state. Instead OTTO silently falls back to a large list of completely unrelated products: `qxzwplkjvbn99` → **1,369 products**, `zzzqqqxxxyyy777` → **711 products** (electric kids' cars, dog plush toys, etc.). The page heading just echoes the gibberish term and the result count is shown as if these were real matches. There is a small "Warum zeigen wir dir diese Produkte?" disclosure, so the fallback is intentional, but a shopper who mistypes gets no signal that nothing matched and is instead shown an irrelevant catalog. Expected: a clear "Leider keine Treffer für …" message (optionally followed by suggestions), not a silent count of unrelated items.

Reproducible across multiple distinct gibberish queries.

**Repro Steps**

1. Navigate to https://www.otto.de and accept the cookie banner.

2. Type a random no-match string (e.g. `zzzqqqxxxyyy777`) into the search box and press Enter.

3. **Observe:** the results page shows "711 Produkte" with unrelated items (kids' electric cars) and no "no results" messaging — the heading simply echoes the typed gibberish.
   ![Result](screenshots/issue-001-result.png)

---

### ISSUE-002: Content images on the homepage have no `alt` text or accessible name (WCAG 1.1.1)

| Field | Value |
|-------|-------|
| **Severity** | low |
| **Category** | accessibility |
| **URL** | https://www.otto.de |
| **Repro Video** | N/A (static, inspected via DOM on load) |

**Description**

On the homepage, 22 of the rendered (`naturalWidth > 0`) `<img>` elements have no `alt` attribute, and 17 of those also have no accessible name from an ancestor link/button. These are meaningful content images, not decorative spacers — e.g. the "Beliebte Kategorien" tiles (Sofas, Jacken, Betten, Bettwäsche, Herren Pullover, Kleiderschränke, rendered at 151×151) and several 600×450 promo images. The category-tile images sit in a `PICTURE > SPAN > DIV > DIV > DIV` structure with no link ancestor and no `alt`, so a screen reader gets no text alternative for them. This fails WCAG 2.1 SC 1.1.1 (Non-text Content). Impact is partially mitigated because adjacent visible text labels exist for some tiles, but the images themselves are announced as nothing.

**Repro Steps**

1. Open https://www.otto.de, accept cookies, and scroll to the "Beliebte Kategorien" section.
   ![Result](screenshots/issue-002-noalt.png)

2. **Observe (DOM):** `Array.from(document.querySelectorAll('img')).filter(i => !i.hasAttribute('alt') && i.naturalWidth > 0).length` returns **22**; filtering further to those with no accessible-name ancestor returns **17**. The category-tile images (151×151) are among them.

---

### ISSUE-003: Console flooded with "language options are not supported" warnings + recurring telemetry failures

| Field | Value |
|-------|-------|
| **Severity** | low |
| **Category** | console |
| **URL** | https://www.otto.de |
| **Repro Video** | N/A (console, captured on load + idle) |

**Description**

The browser console on the homepage is noisy with errors and warnings that indicate client-side defects:

| Count | Message |
|------:|---------|
| 150 | `[warning] The requested language options are not supported.` |
| 15 | `[error] Failed to load resource: the server responded with a status of 429 ()` |
| 9 | `[warning] [Elastic APM] Dropped payload due to filtering!` |
| 5 | `[warning] [Elastic APM] Failed sending events! AbortError: signal is aborted without reason` |
| 2 | `[error] Failed to load resource: the server responded with a status of 404 ()` |

The most prominent is **"The requested language options are not supported."** — this is a JS `Intl` API error (an unsupported/malformed locale string passed to `Intl.NumberFormat`/`DateTimeFormat` or `toLocaleString`). It fires ~10× on every page render and accumulated 150 occurrences in one session, which is pure console noise pointing at a locale-handling bug. The recurring **HTTP 429** (one roughly every 30–60s, on a timer) plus the Elastic APM "Failed sending events" / "Dropped payload" warnings indicate a telemetry/tracking beacon that is being rate-limited and failing to deliver — analytics data is likely being lost. (Note: the 429 frequency may be partly amplified by automated navigation, but the timer-based recurrence while idle and the APM failures are independent of that.)

Saved aggregate: `dogfood-output/console-summary.txt`.

**Repro Steps**

1. Open https://www.otto.de, accept cookies, open DevTools → Console.
   ![Home](screenshots/issue-003-home.png)

2. **Observe:** repeated `The requested language options are not supported.` warnings on load, and periodic `429` / Elastic APM send failures while the tab sits idle.

---

### ISSUE-004: Unknown filter query-param crashes search results into a persistent error state ("reload" doesn't fix it)

| Field | Value |
|-------|-------|
| **Severity** | medium |
| **Category** | functional |
| **URL** | https://www.otto.de/suche/laufschuhe%20herren/?marke~sind=nike |
| **Repro Video** | videos/issue-004-repro.webm |

**Description**

Appending an unrecognized filter query parameter to a search-results URL does not get ignored gracefully — it throws the entire results page into an error/fallback state. With the parameter `?marke~sind=nike` on `/suche/laufschuhe herren/`:

- A red error box appears: **"Es konnten nicht alle Filter geladen werden. Bitte lade die Seite noch einmal."**
- A banner replaces the results: **"Hoppla, da ist etwas schiefgegangen. Unser System hat einen Schluckauf – sollte schnell vorbei sein. Hier findest du Artikel, die dir auch gefallen könnten."**
- The product count and the real result grid disappear and are replaced by a generic **"Ähnliche Artikel"** list.

The same URL **without** the parameter loads normally ("1.973 Produkte", full filter sidebar). The broken state is **deterministic**: reproduced 4+ consecutive times, and a page **reload does not resolve it** — directly contradicting the error message's own instruction to "Bitte lade die Seite noch einmal."

**Param handling is inconsistent:** an unknown *sort* value (`?sortiertnach=bogusvalue123`) is handled gracefully — the server strips it and redirects to the clean URL with normal results. But unknown *filter-shaped* params hit the filter service and crash it: both `?marke~sind=nike` and `?seite=2` / `?seite=99999` reliably produce the error state. (OTTO's results use scroll-based loading, not a `?seite=` param, so `seite` is simply unrecognized — confirming any unrecognized filter-shaped param breaks the page.)

Expected: an unknown/stale query parameter should be ignored (fall back to the normal result set, as `sortiertnach` already does), not degrade the whole page into an unrecoverable error. Real-user relevance: shared/bookmarked filter URLs, links from old emails/campaigns/affiliates, or any future change to OTTO's filter-param schema would strand users on this error page — and the page's own "reload" recovery advice does not work.

**Repro Steps**

1. Open the clean search URL `https://www.otto.de/suche/laufschuhe%20herren/` — normal results render ("1.973 Produkte", filter sidebar, product grid).
   ![Step 1](screenshots/issue-004-step-1.png)

2. Navigate to the same URL with an unknown filter param appended: `https://www.otto.de/suche/laufschuhe%20herren/?marke~sind=nike`. The page shows the red "Es konnten nicht alle Filter geladen werden" box and the "Schluckauf" error banner, replacing results with "Ähnliche Artikel".
   ![Step 2](screenshots/issue-004-step-2.png)

3. **Observe:** Reload the page as the error message instructs — the error state **persists** (product count still gone, "Ähnliche Artikel" still shown). The advised recovery action does not work.
   ![Step 3 — after reload, still broken](screenshots/issue-004-step-3.png)

   ![Annotated error state](screenshots/issue-004-result.png)

---

### ISSUE-005: Broken heading semantics — multiple `<h1>`s per page, and legal pages have no `<h1>` for their own content

| Field | Value |
|-------|-------|
| **Severity** | low |
| **Category** | accessibility |
| **URL** | https://www.otto.de/impressum/ (also /agb/, homepage) |
| **Repro Video** | N/A (static, inspected via DOM) |

**Description**

The document heading structure is malformed site-wide, which hurts screen-reader heading navigation (WCAG 1.3.1 Info and Relationships) and SEO:

- **Multiple `<h1>` per page.** `/impressum/` and `/agb/` each contain **3 `<h1>` elements**; the homepage contains **4**. Pages should have a single, descriptive top-level heading.
- **Hidden component headings leak into every page's outline.** Two of the h1s — `"E-Mail-Adresse bestätigen & fertig!"` and `"Keine E-Mail erhalten?"` — come from an inactive email-confirmation widget that is rendered hidden but still present in the DOM, so they pollute the heading outline of unrelated pages (homepage, Impressum, AGB).
- **The page's actual subject has no heading.** On `/impressum/`, the visible "Impressum" headline is a styled `<div>` (`font-size: 24px`), **not** a heading element. No `<h1>/<h2>/<h3>` on the page contains the word "Impressum". The only *visible* `<h1>` is `"Newsletter anmelden & Vorteile sichern"` (a footer module). So a screen-reader user navigating by headings is told the page's top-level heading is "Newsletter anmelden", not "Impressum" — and search engines see the same mismatch. `/agb/` has the identical problem.

**Repro Steps**

1. Open https://www.otto.de/impressum/. The "Impressum" headline is visible at the top.
   ![Impressum page](screenshots/issue-005-impressum.png)

2. **Observe (DOM):**
   - `document.querySelectorAll('h1').length` → **3** on `/impressum/` and `/agb/`, **4** on the homepage.
   - The visible "Impressum" headline element is a `DIV` (`fontSize: 24px`), not a heading.
   - The only visible `<h1>` is `"Newsletter anmelden & Vorteile sichern"`; the two others (`"E-Mail-Adresse bestätigen & fertig!"`, `"Keine E-Mail erhalten?"`) are hidden widget headings.
   - No heading element on the page contains "Impressum".

---
