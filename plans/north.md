---
title: "Label the north region"
type: feature
status: built
created: '2026-12-19'
baseline_revision: '743d1cdd9496fbb1a041e6a120b141fe06673cba'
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

The north display still shows a placeholder. Set its label to blue for the sample. Preserve the format and the other region's data.

## Boundaries & Constraints

The only product change is north.json. No network calls, commits or edits to this plan by the implementer.

## I/O & Edge-Case Matrix

| Input | Result |
|---|---|
| north.json | Exactly one line with the JSON below and a final LF |

</frozen-after-approval>

## Code Map

north.json is a data file at the project root.

## Tasks & Acceptance

- [x] Replace the placeholder in north.json with the exact bytes verified below.

## Implementation Notes

The byte comparison passed, including the final LF. The south region was unchanged.

## Plan Change Log

## Review Triage Log

Quick review found no issues.

## Verification

```sh
printf '%s\n' '{"label":"blue"}' | cmp - north.json
```
