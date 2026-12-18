
## Synthesis

### Completion Status
- Date: 2026-12-16
- Status: COMPLETE
- Completed by: Web GUI Specialist Agent
- Research brief: none found

### Outcome Summary

The Change credential wizard's "Review and apply" step no longer squeezes the Proposed URL input into a narrow table column. Each repository is now a vertical card inside a wider modal, so the whole proposed URL is visible and editable, and the modal scrolls vertically when there are several repositories.

### Interface Implementation Summary
- Step 2 of `credential-switch-wizard.js` renders a list of per-repository cards: name and status, current URL, full-width proposed URL input, changes text, and the blocked reason where one applies.
- A `.modal--wizard` width modifier (up to 1100px) is layered on `.modal--wide` in `styles.css`, with a full-width fallback on narrow viewports.
- Behavior is unchanged: test connection, blocked rows, apply loop, retries and clone results work as before. The visible "Proposed URL" label is now tied to its input.

### Documentation Updates
- `docs/agents/project-manifest/gui-frontend.md`: updated the wizard's stage 2 description (card list instead of table) and the modal class names.

### Verification Summary
- Browser checks: opened the wizard against the live app on a real repository, moved from stage 1 to stage 2 and inspected it at a desktop width and a phone width.
- Accessibility and responsive audit: the input is a labelled text field and stays reachable from the keyboard; the scroll region stays focusable; the existing keyboard walkthrough and tab-trap tests pass; no new motion; at phone width the modal fits the viewport with no horizontal overflow. Contrast uses existing tokens. A 200% zoom check was not run separately; at that zoom the layout behaves like the narrow-viewport case, which was checked.
- Tests run: `node --test gui/public/js/components/credential-switch-wizard.test.mjs` (one selector updated from the old table cell to the new current-URL element).
- Static analysis run: none configured for the GUI scripts.
- Result: PASS

### Interface Insights

#### Implementation Decisions
- [MEDIUM] (decision) gui/public/js/components/credential-switch-wizard.js: Replaced the five-column review table with a vertical list of per-repository cards. A table cannot give a long URL input room inside a modal, and single-repository migration is the typical case, so scrolling costs little.
- [LOW] (decision) gui/public/css/styles.css: Added a small `.modal--wizard` modifier on top of `.modal--wide` instead of editing `.modal--wide`, which `store-materialize-dialog.js` also uses.

#### Follow-Up Items
- [LOW] (consistency) gui/public/js/components/credential-switch-wizard.js: The proposed URL input has both a visible label and an `aria-label`. The `aria-label` wins as the accessible name, which is fine, but the pattern is redundant and could be simplified with `aria-labelledby`.
- [LOW] (visual-bug) gui/public/css/styles.css: At a phone width the page behind the modal scrolls horizontally. This predates the change and comes from the repository detail page.

### Additional Comments
- Dark mode was not rendered in the browser. The styles use the existing color tokens only.
