# BEHAVIOR.md

The behavioral spec this repo is checked against, and how it's enforced.

## Where the spec actually lives

**Not in this file, and not anywhere else in this git tree.** The `UXSense
behavioral drift` check that runs on pull requests here is an external
GitHub check (see its `details_url`, which points to `uxsense.ai`, not to
this repo's Actions runs). It is driven entirely by recorded user sessions
held in UXSense's own backend for this project, keyed by
`VITE_UXSENSE_PROJECT_ID` (see `.env.example` and `README.md`). There is no
committed spec file the check reads, and this document does not attempt to
be one — it's a plain-language description of that live contract, kept in
sync by hand.

If that ever changes — if the check starts reading a committed file instead
of hosted session data — this is the path it should read from, and this
file's content should become that file's content rather than a duplicate.

## What gets recorded

Real, synthetic-but-real interaction with the deployed site (never AI-
generated, never real customers — see the README's ground rules). Each
recorded session resolves to a **journey**: a named goal plus the sequence
of steps a user actually took to complete it, per device class.

Three journeys are recorded for this demo, both directly named in Drift's
own check output on PR #2:

- **Book a seat (the primary goal) (mobile)** — search → choose a service →
  passenger details → payment → confirmation.
- **Check times and fares (mobile)** — search → choose a service, without
  completing booking.
- **Resume or change a search (mobile)** — return to an in-progress search
  and modify it.

Desktop variants of the same three journeys are recorded too. The demo's
known regression (PR #2, `tidy/uniform-service-card-height`) only breaks the
mobile variants — desktop replay of the same three journeys passes clean,
which is itself part of the spec: **device class is part of the journey
identity**, not a detail layered on top.

## What "broken" means

A journey is broken when its recorded path can no longer be replayed to
completion against a PR's preview deploy. Replay uses a real
`page.mouse.click()` at the recorded element's screen coordinates — not a
test-framework `locator.click()`, which auto-scrolls the target into view
(including scrolling an `overflow: hidden` ancestor into view, which no real
user's click can do). A step fails when the element found at those
coordinates via `document.elementFromPoint()` is not the element the
recorded session actually reached.

This is a deliberate, narrow definition: it does not care what changed in
the code, what changed in a component's structure, or whether unit tests or
typecheck pass. It cares only about whether the previously-recorded path
still resolves to the same clickable target it used to.

## Severity

One signal blocks: **`path_broken`** — a recorded path that used to
complete no longer does. It is reported per-journey, per-device-class, with
the step at which the path broke and why (`unreachable: a real click at
this element's centre lands on <element> — covered or clipped`, or
equivalent).

Nothing else in Drift's behavioral tier is a blocking signal on this repo.
Component-level stamping (`@uxsense/stamp`, uploaded via
`npm run upload-manifest`) is a separate, non-blocking tier that diffs
component manifests between base and head commits — it catches structural
changes to components, not reachability. On PR #2 it reads clean, because a
pure stylesheet change touches no component stamp; the replay tier exists
precisely because that gap is structural, not a bug in the component tier.

## Coverage

Every recorded interaction on file for this project must resolve to an
identity before a check run is considered complete — see "Identity
resolution coverage" in the check output. Sessions that can't be resolved
don't silently drop; they'd hold coverage below 100% and would be visible
as such in the check run.

## Why this exists

Unit tests, typecheck, and a green build all pass on PR #2. None of them
encode what a real user's click actually lands on. That gap — reachable in
a test framework, unreachable to a real pointer — is what this spec is
built to catch, and is the entire point of this repository. See PR #2 for a
live, inspectable instance of it.
