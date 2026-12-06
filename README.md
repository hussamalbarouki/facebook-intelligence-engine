# Facebook Intelligence Engine

> A self-hosted experimental API for read-only extraction of accessible Facebook post interactions using browser automation.

**Stack:** Python · FastAPI/Uvicorn · Playwright · Chromium · Docker

## Overview

- Reads visible comments and reactions without performing engagement actions.
- Supports bounded pagination, job diagnostics, and coverage reporting.
- Provides a browser-based engine and optional legacy adapters.

**Limitations:** Facebook may restrict or withhold data. Results can be partial; synthetic tests do not establish live Facebook coverage. Use only with authorized access and respect applicable privacy and platform requirements. Not affiliated with Meta.

## Documentation

- [Engine architecture and deployment](docs/ENGINE_READ_ONLY_V2.md)
- [Browser login and security](docs/BROWSER_LOGIN.md)

## Release notes and technical history

## Pagination and reaction improvements: v2.2.1

This release addresses a real incomplete export: on the Reel
`https://www.facebook.com/reel/3181543935372005/`, the client requested
100 comments and 100 reactors but extracted 20 and 2.

New evidence-driven pagination:
- A comment panel may contain multiple scrollable panes; the reader tries
  multiple eligible panels instead of repeatedly targeting the first.
- If Facebook offers the `Most relevant` filter, select the explicit
  `All comments` option (including international-language equivalents).
- More conservative stop reasoning differentiates an exhausted pane from
  responses that arrived without recognizable comment records; results remain
  `complete:false` unless completeness can actually be proven.
- Reaction list scrolling follows visible profile links and handles nested
  scrollable sections rather than scrolling the header/first pane forever.
- Explicit `All` reaction tab is selected when available; no Like, Follow,
  Comment, Send or Reply action is used.
- The output includes additional coverage evidence:
  `comment_all_comments_selected`, `reaction_all_tab_selected`,
  `reaction_scroll_moves`, and `reaction_dialogs_recognized`.

Evidence limits:
- A requested limit of 100 is not evidence that Facebook makes 100 unique
  comments or reactor identities available. The 20/2 export is demonstrably
  partial; the source does not provide a reliable total count.
- If Facebook withholds deeper pages or a reaction identity, do not fabricate
  missing users and never mark an incomplete result complete.
- The authenticated session and exact production Facebook markup must still
  be tested on Coolify. The Docker smoke tests use synthesized browser DOM
  and confirm only the behavior of our code, not Facebook data coverage.

## Latest extraction improvements: v2.2.0

- The first 20 Facebook comments are only the initial batch, not proof that the full thread has loaded. The new independent pagination helper scrolls the actual comments pane, clicks only read-only Load more / View replies actions, and collects unique IDs across up to 80 bounded passes. It monitors progress and stops clearly rather than declaring completion.
- A guarded reaction-list reader opens only explicit read-only 'See who reacted' / reaction-count controls; it never clicks Like or any toggle with aria-pressed. Reaction usernames are returned only when the list is actually accessible.
- **Check the job requested limit.** If your PHP dashboard submits `comments_limit: 20`, the engine will correctly stop at 20 even when more are visible. To test larger pulls, submit `comments_limit: 200` (or more up to the documented caps).
- Internal hard caps: 500 comments, 300 reactors per attempt; actual coverage depends on Facebook. Results include stop reasons, effective limits, scroll passes and whether a list of reactors was accessible.
- CI includes a real Chromium synthetic infinite-scroll case that starts with 20 and verifies that at least 60 different comments and reaction identities are found, without clicking Like. This is not a live Facebook authenticated test; that still requires a successful job with your Coolify profile.

---

## Facebook Intelligence Engine v2.2.0

**Current production engine:** independent read-only Playwright engine with persistent human-signed-in Chrome profile, multilingual comment navigation and parser. The previous GraphQL/HTML adapters are only used when FB_ENGINE=legacy is explicitly selected.

Browser login: `https://dia.ee-link.info/browser-login` (requires the API key and a persistent `/data` volume; available after deploying v2.1.1). Read [installation and security](docs/BROWSER_LOGIN.md).

Read [V2 engine architecture, languages, tests and deployment](docs/ENGINE_READ_ONLY_V2.md).

---


## v1.3.1 — runtime reliability fix

The API now runs Uvicorn as PID 1 directly. Chromium operates headlessly only
inside the browser fallback. The public API is independent of a virtual X display
and container starts do not need Xvfb. GitHub Actions validates `/healthz`
from an actual running Docker container before reporting a successful release.

If a preceding build caused HTTP 503, first restore the previous stable image
pinned by commit, then redeploy v1.3.1 after its GitHub Actions release succeeds.

## v1.3.3 — Browser-first extraction and per-job live diagnostics

This version addresses a real production log pattern: Facebook loaded nine
GraphQL responses, but the extractor found no verifiable comments or reactors.

What changed:
- Browser-first (controlled by FB_BROWSER_FIRST=1, the default) tries real
  Facebook UI and its own GraphQL responses *before* costly 96-script doc-id
  discovery. If no verified interactions exist, legacy adapters remain available.
- Browser now attempts to open a post's comments entry first, then expands
  comment and reply controls in several languages. A reaction list is attempted
  only through recognized read-only controls.
- Browser GraphQL JSON parsing accepts more verified Comet comment shapes,
  nested body text and reactor IDs where Facebook omits profile URLs.
- Authenticated POST /v1/jobs/{job_id}/browser-diagnostics uses the existing
  server-side cookie vault, never user-supplied cookies. The result contains
  structural counters only: GraphQL response counts, count of comment-shaped
  nodes, comment/reaction container counts, DOM comment-link counts, open/expand
  action counts and login-wall classification. No bodies, Facebook names,
  tokens, cookies or screenshots are returned.
- A synthetic page is exercised inside the real Chromium binary during the
  Docker image build. This is a browser-level functional test, but **not a
  live authenticated Facebook extraction test**.

If diagnostic says no_interaction_payloads_observed, Facebook did not deliver
a recognizable comment/reaction container in the observed responses. It does
not establish that no comments exist. When it says
interaction_shapes_unrecognized, real interaction-shaped structures were
observed but our parser did not verify items, requiring schema-level adaptation.

We cannot extract actual Facebook cookies from prior screenshots, access your
Coolify secret vault externally, or make a live authenticated claim from CI.
The new protected diagnostic endpoint must run **on your server** to test the
actual session and the actual post.

Limits remain in place: 1 browser at once, 55-second bounded attempt, at most
100 comments and 100 reactors per browser attempt; no raw GraphQL responses
are logged or persisted.

## v1.3.3 — browser visibility and release reliability

- Facebook UI classification is collected at three phases: after hydration,
  after opening a comment-list control, and after comment expansion. The
  diagnostic endpoint reports only counts and categorical statuses.
- The browser waits for the initial React hydration and can open comment counts
  exposed as custom role=button controls. Scroll targets include actual
  scrollable comment dialogs; no Like, Follow, Reply or Send action is used.
- Reactor records without profile URLs are now deduplicated by actor ID, not
  all collapsed into a None key.
- When the browser observes no verifiable interactions, the user-visible job
  error is BROWSER_NO_VERIFIABLE_INTERACTIONS rather than the secondary legacy
  GRAPHQL_DOC_ID_UNAVAILABLE failure.
- The CI release process only pushes the latest Docker image after all tests
  and a running-container /healthz check succeed. A failed smoke test cannot
  overwrite the last known good latest image.
- This version has offline browser and API tests only. It is **not verified
  against the user's live Facebook post**. Run the authenticated
  POST /v1/jobs/{job_id}/browser-diagnostics on your VPS and check the
  initial, after-open, and final UI classifications.

The service cannot guarantee extraction from Facebook pages that withhold
comments or individual reactor identities from the authenticated session.
