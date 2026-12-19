---
title: "Pretty-print the south label"
type: feature
status: ready-for-dev
created: '2026-12-19'
baseline_revision: ''
route: full
route_source: pinned
risk: low
review: quick
review_source: pinned
lenses_ran: []
review_loop_iteration: 0
context:
  - README.md
  - south.json
---

<frozen-after-approval reason="approved sample">

## Intent

The compact south sample is hard to read. Format it as three lines with a two-space indent. Preserve the gold label and the other region's data.

## Boundaries & Constraints

The only product change is south.json. No network calls, commits or edits to this plan by the implementer.

## I/O & Edge-Case Matrix

| Input | Result |
|---|---|
| south.json | Exactly three lines as verified below, including final LF |

</frozen-after-approval>

## Code Map

south.json is a data file at the project root.

## Tasks & Acceptance

- [ ] Format south.json with the exact bytes verified below.

## Implementation Notes

## Plan Change Log

## Review Triage Log

## Verification

```sh
printf '%s\n' '{' '  "label": "gold"' '}' | cmp - south.json
```
