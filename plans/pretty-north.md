---
title: "Pretty-print the north label"
type: feature
status: built
created: '2026-12-19'
baseline_revision: '4a654ef3e4859b082830ec99cedb9033ea7d7144'
route: full
route_source: pinned
risk: low
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - README.md
  - north.json
---

<frozen-after-approval reason="approved sample">

## Intent

The compact north sample is hard to read. Format it as three lines with a two-space indent. Preserve the blue label and the other region's data.

## Boundaries & Constraints

The only product change is north.json. No network calls, commits or edits to this plan by the implementer.

## I/O & Edge-Case Matrix

| Input | Result |
|---|---|
| north.json | Exactly three lines as verified below, including final LF |

</frozen-after-approval>

## Code Map

north.json is a data file at the project root.

## Tasks & Acceptance

- [x] Format north.json with the exact bytes verified below.

## Implementation Notes

## Plan Change Log

## Review Triage Log

## Verification

```sh
printf '%s\n' '{' '  "label": "blue"' '}' | cmp - north.json
```
