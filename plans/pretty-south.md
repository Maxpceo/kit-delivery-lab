---
title: "Pretty-print the south label"
type: feature
status: built
created: '2026-12-19'
baseline_revision: 'a2bd288d6461e86000b61f9b9f6f7011c7b4bf69'
route: full
route_source: pinned
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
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

- [x] Format south.json with the exact bytes verified below.

## Implementation Notes

## Plan Change Log

## Review Triage Log

## Verification

```sh
printf '%s\n' '{' '  "label": "gold"' '}' | cmp - south.json
```
