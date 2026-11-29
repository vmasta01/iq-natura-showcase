# IQNatura Website — Architecture

This document describes how iqnatura.com is built: its parts, how requests move through it, and the decisions behind it. Diagrams use Mermaid, which GitHub renders inline.

**Contents**

1. [Goals and constraints](#1-goals-and-constraints)
2. [System context](#2-system-context)
3. [Components](#3-components)
4. [Front-end module map](#4-front-end-module-map)
5. [Key flows](#5-key-flows)
6. [Pricing model](#6-pricing-model)
7. [Internationalization](#7-internationalization)
8. [Privacy and analytics](#8-privacy-and-analytics)
9. [Security](#9-security)
10. [Quality attributes](#10-quality-attributes)
11. [Deployment](#11-deployment)
12. [Roadmap](#12-roadmap)

---

## 1. Goals and constraints

| Goal | What it means for the design |
|---|---|
| **Price before contact** | The estimate must work with no address, no login and no server round-trip, so pricing runs in the browser. |
| **Convert to an assessment** | The request form is short, pre-filled from the estimate, and resilient to network retries. |
| **Bilingual North Texas audience** | Every visible string is translatable; switching language never loses state. |
| **Owner-maintained** | One person maintains the site with AI coding help, so there's no build tooling, no framework upgrades and plain files only. |
| **Trustworthy** | No tracking without consent, a strict CSP, and no third-party scripts beyond the consent-gated tag manager. |

## 2. System context

```mermaid
flowchart LR
    visitor(["Visitor<br/>business · HOA · homeowner"])
    owner(["IQNatura team"])

    subgraph web["iqnatura.com"]
        site["Static site<br/>HTML · CSS · JS"]
        api["PHP API<br/>api/status.php<br/>api/requests.php"]
    end

    gtm["Google Tag Manager<br/>(only after opt-in)"]
    store[("Lead store")]

    visitor -- "HTTPS: browse, estimate" --> site
    site -- "fetch: CSRF + submit" --> api
    api --> store
    owner -- "reviews requests,<br/>schedules assessments" --> store
    site -. "consented analytics" .-> gtm
```

The browser does almost all of the work. The server is involved only to issue a CSRF token and to accept an assessment request.

## 3. Components

```mermaid
flowchart TB
    subgraph browser["Browser"]
        html["index.html<br/>markup + data-i18n keys"]
        css["site.css<br/>design tokens + layout"]
        sitejs["site.js<br/>i18n dictionary · t() · money() · language switch"]
        pricing["pricing.js<br/>pure pricing engine"]
        home["home.js<br/>estimator UI · request form"]
        funnel["funnel.js<br/>consent banner · funnel events"]
        boot["inline bootstrap (CSP-hashed)<br/>consent-gated GTM loader"]
    end

    subgraph server["Server"]
        status["api/status.php<br/>readiness + CSRF token"]
        requests["api/requests.php<br/>validate · dedupe · save"]
    end

    home --> pricing
    home --> sitejs
    funnel --> sitejs
    boot -. "listens for iqnatura:consent" .-> funnel
    home -- "GET" --> status
    home -- "POST form" --> requests
```

| Component | Responsibility | Size |
|---|---|---|
| `index.html` | Page structure; every string carries a `data-i18n` key | ~290 lines |
| `site.css` | Design tokens (`--ink`, `--teal`, `--paper`, …) and all styles | ~780 lines |
| `site.js` | EN/ES dictionary (~660 keys), `t()`, currency/number formatting, language toggle, `site:language` event | ~2,000 lines |
| `pricing.js` | Plans, rates, acreage tiers, minimums; no DOM access | ~120 lines |
| `home.js` | Estimator form, result panel, URL sync, request form, backend check, submission | ~800 lines |
| `funnel.js` | Consent banner and browser-only quote funnel events | ~95 lines |
| `api/status.php` | Health check that returns `{ ready, csrf_token }` | — |
| `api/requests.php` | Lead intake: validation, rate limiting, idempotency, persistence | — |

## 4. Front-end module map

Each script is an IIFE that exposes at most one global, so load order is the only coupling.

```mermaid
flowchart LR
    pricing["pricing.js<br/>→ window.IQNaturaPricing<br/>(also CommonJS)"]
    site["site.js<br/>→ window.IQNaturaSite"]
    funnel["funnel.js<br/>→ window.IQNaturaFunnel"]
    home["home.js<br/>(no global)"]

    site --> funnel
    site --> home
    pricing --> home
    funnel -. "track()" .-> home
```

**Contracts between modules**

| Contract | Producer | Consumer |
|---|---|---|
| `IQNaturaPricing.estimate(plan, customer, area, unit)` → result or `null` | `pricing.js` | `home.js` |
| `IQNaturaSite.t(key, values)`, `.money(n)`, `.language()` | `site.js` | all |
| `site:language` DOM event | `site.js` | `home.js`, `funnel.js` |
| `iqnatura:consent` DOM event | `funnel.js` | inline GTM bootstrap |
| `IQNaturaFunnel.track(name, metadata)` | `funnel.js` | `home.js` |

## 5. Key flows

### 5.1 Instant estimate

```mermaid
sequenceDiagram
    actor V as Visitor
    participant H as home.js
    participant P as pricing.js
    participant U as URL

    V->>H: choose property, plan, area
    H->>U: replaceState(?customer&plan&area&unit)
    H->>P: estimate(plan, customer, area, unit)
    alt valid (0.5–5 acres, plan offered)
        P-->>H: { monthly, annual, minimumApplied, … }
        H-->>V: show price + "Request assessment"
    else Pro plan, < 0.5 or > 5 acres, "help me measure"
        P-->>H: null
        H-->>V: custom-quote panel → assessment
    end
```

No network call is made. Reloading or sharing the URL restores the same estimate.

### 5.2 Assessment request

```mermaid
sequenceDiagram
    actor V as Visitor
    participant H as home.js
    participant S as api/status.php
    participant R as api/requests.php

    V->>H: submit form
    H->>H: client-side validation
    H->>S: GET (same-origin, no-store, 10 s timeout)
    S-->>H: { ready: true, csrf_token }
    H->>H: Idempotency-Key = new key,<br/>or reuse it if the payload is unchanged
    H->>R: POST form + X-CSRF-Token + Idempotency-Key (30 s timeout)
    alt saved
        R-->>H: 200 { saved: true, request_id: "IQN-…" }
        H-->>V: success panel with reference
    else rejected
        R-->>H: 403 / 409 / 422 / 429 / 5xx
        H-->>V: specific, translated error message
    end
```

Design points:

- **Fail closed.** If the status check fails, the form says requests are unavailable rather than pretending to send.
- **Safe retries.** A network retry with identical data reuses its idempotency key, so a flaky connection can't create duplicate leads.
- **Strict response checks.** The client accepts success only if the response is JSON, `saved === true`, and the reference matches `^IQN-[A-F0-9]{24}$`.
- **Spam control.** A hidden honeypot field plus server-side rate limiting, which surfaces as 429.

### 5.3 Consent and analytics

```mermaid
stateDiagram-v2
    [*] --> Unset: first visit
    Unset --> Granted: "Allow optional analytics"
    Unset --> Denied: "Essential only"
    Granted --> Denied: Privacy choices page
    Denied --> Granted: Privacy choices page

    state Granted {
        [*] --> GTMLoaded
        GTMLoaded: GTM loads, Consent Mode analytics granted
        GTMLoaded --> Funnel
        Funnel: session id + funnel events in sessionStorage
    }
    state Denied {
        [*] --> Clean
        Clean: no GTM, funnel storage cleared
    }
```

## 6. Pricing model

All rules live in `pricing.js`. Rates are monthly, and every plan includes up to **28 mowings per year**.

| Plan | Business / church / school | HOA common areas | Homeowner | Method |
|---|---|---|---|---|
| **Essential** (robotic mowing) | $150 per acre | not offered | $130 per acre | per maintained acre |
| **Plus** (mowing, edging, trimming, cleanup) | $280 first acre | $373 first acre | $262 first acre | progressive marginal acreage |
| **Pro** (specialty grounds services) | quoted | quoted | quoted | custom |

**Plus acreage tiers** (marginal, like tax brackets):

| Acre band | Rate |
|---|---|
| 0–1 | 100 % of base |
| 1–2 | 96 % |
| 2–3 | 93 % |
| 3–5 | 89 % |

**Guards**

- Standard estimates cover **0.5–5 mowable acres**. Outside that range, or for Pro, `estimate()` returns `null` and the UI routes to a custom assessment.
- Minimums: Essential bills at least one acre; Plus bills at least 75 % of its base rate.
- Area can be entered in acres or square feet (43,560 sq ft = 1 acre).

**Worked examples** (from `pricing.js`):

| Input | Monthly |
|---|---|
| Business, Plus, 1 acre | $280.00 |
| Business, Plus, 2.5 acres | $679.00 |
| Business, Essential, 2 acres | $300.00 |
| Homeowner, Essential, 0.5 acres | $130.00 (minimum) |
| HOA, Plus, 0.5 acres | $279.75 (minimum) |

Because the engine is a pure function that also loads under Node (`require('./pricing.js')`), it can be unit-tested without a browser.

## 7. Internationalization

- **Dictionary.** `site.js` holds one `copy` object: `key → [english, spanish]`.
- **Binding.** Markup uses `data-i18n` (text), `data-i18n-aria` (aria-label) and `data-i18n-placeholder`.
- **Language resolution.** `?lang=` beats the saved choice in `localStorage` (`iqnatura-language`), which beats the `en` default.
- **Switching.** `apply()` rewrites every bound node, updates `<html lang>` and internal links, then fires `site:language` so dynamic content (prices, results, errors) re-renders in place.
- **Formatting.** Currency and numbers use `en-US` / `es-US` locales.

## 8. Privacy and analytics

| Storage key | Where | Purpose | Requires consent |
|---|---|---|---|
| `iqnatura-language` | localStorage | Remember EN/ES | No (essential) |
| `iqnatura-analytics-consent-v2` | localStorage | Remember the consent choice | No (essential) |
| `iqnatura-quote-session` | sessionStorage | Anonymous funnel session id | **Yes** |
| `iqnatura-funnel-events` | sessionStorage | Funnel events for this tab | **Yes** |

`funnel.js` supports four events: `quote_started`, `quote_completed`, `assessment_started` and `lead_submitted`. Each is recorded at most once per session and tagged with language, page and UTM source. Denying consent deletes the funnel keys immediately.

> **Current wiring:** on the estimate page only `lead_submitted` is fired (from `home.js`). `assessment_started` fires only when `data-page="home"`, and the estimate page uses `data-page="mockup"`; `quote_started` and `quote_completed` aren't called yet. See the roadmap.

Google Tag Manager loads only after opt-in, with Google Consent Mode v2 defaults of `analytics_storage`, `ad_storage`, `ad_user_data` and `ad_personalization` all set to *denied*, then `analytics_storage` upgraded to *granted*. Ad storage stays denied.

`robots.txt` disallows `/api/`.

## 9. Security

Response headers served on every page:

| Header | Value (summary) |
|---|---|
| `Content-Security-Policy` | `default-src 'none'`; scripts from `'self'` + one SHA-256-hashed inline bootstrap + `gtm.js`; `style-src 'self'`; no inline style/script attributes; `connect-src 'self'`; `form-action 'self'`; `frame-ancestors 'none'`; `object-src 'none'`; `base-uri 'none'`; `upgrade-insecure-requests` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | camera, microphone, geolocation, payment, USB disabled |

Application controls:

- A CSRF token is issued by `status.php` and sent as `X-CSRF-Token`; the client checks it is 64-char hex before use.
- Idempotency keys prevent duplicate leads.
- Rate limiting (429), validation errors (422), expired session (403) and conflict (409) each map to a distinct user message.
- A honeypot field catches bots.
- No secrets ship to the client; the only public identifier is the GTM container id.

## 10. Quality attributes

| Attribute | Approach |
|---|---|
| **Performance** | No framework or bundle; ~6 small files; video and images are self-hosted; GTM is deferred until consent. |
| **Accessibility** | Native radios and checkboxes with labels, `aria-live` price updates, ≥ 44 px targets, visible focus rings, `prefers-reduced-motion` honored, WCAG 2 AA contrast (checked with axe). |
| **Resilience** | Every `localStorage` / `sessionStorage` call is wrapped in try/catch; fetches have timeouts; the form fails closed. |
| **Maintainability** | Plain files, one global per module, pricing isolated from UI, translation keys instead of hard-coded copy. |
| **SEO** | Static HTML content, sitemap, `robots.txt`, a custom 404 page. |

## 11. Deployment

```mermaid
flowchart LR
    dev["Local edit<br/>VS Code + AI coding agent"] --> branch["Feature branch<br/>GitHub"]
    branch --> pr["Pull request<br/>review + checklist"]
    pr --> main["main"]
    main --> host["Upload to host<br/>static files + api/"]
    host --> cdn["CDN edge<br/>HTTPS + security headers"]
    cdn --> users(["Visitors"])
```

- **No build step.** The files in the repository are the files that are served.
- **Cache busting.** Assets are referenced with a `?v=<hash>` query; bump it whenever a file changes.
- **Release checks.** Price spot checks, the EN/ES toggle, one real test request, a mobile layout check at 390 px, and an axe scan.

## 12. Roadmap

| Item | Status |
|---|---|
| Redesigned estimate screen with video banner and live price | In progress |
| Fire `quote_started` / `quote_completed` / `assessment_started` from the estimate page | Planned |
| Unit tests for `pricing.js` (runs under Node today) | Planned |
| CI: HTML validation, axe and price checks on pull requests | Planned |
| Automated intake workflow for HOA requests | Planned |

---

The architecture is documented here; the source repository is private.

© Victor Mastache. All rights reserved.
