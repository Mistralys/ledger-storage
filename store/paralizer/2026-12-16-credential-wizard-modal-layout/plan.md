# Credential wizard modal layout

## Summary

The "Change credential" wizard's step 2 ("Review and apply") renders repositories in a five-column table inside a modal. The Proposed URL input is squeezed to a few characters wide, making it unusable. The goal is a roomier modal with a vertical per-repository layout where the proposed URL input spans the full width.

## Scope

- Step 2 of `credential-switch-wizard.js` lays out each repository as a vertical block (name, current URL, proposed URL input, changes, status) instead of table columns.
- The proposed URL input is full width and comfortably readable on desktop and narrow viewports.
- The modal is wide enough for long URLs and scrolls vertically when it has many repositories.
- Existing behavior (test connection, blocked rows, apply loop, clone results, accessibility semantics) is unchanged.

## Out of Scope

Step 1 layout, other modals, and backend behavior.

> Ad-hoc plan created from a direct user request; no formal planning pass was run.
