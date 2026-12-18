
## Synthesis

### Completion Status
- Date: 2026-12-16
- Status: COMPLETE
- Completed by: Web GUI Specialist Agent
- Research brief: none found
- Archived in Ledger: 2026-12-16

### Outcome Summary

The Repositories screen was tidied: row action buttons no longer wrap, the change-credential toolbar is spaced off the list, and the list now sits in a card. The primary "+ Add Repository" action moved to the page header.

### Interface Implementation Summary
- Rework: an inline search box in the toolbar filters rows by label and URL (instant, case-insensitive, "x of y" counter, no-match message, Escape to clear).
- Rework 2: the dedicated "Change credential… (n)" button became a "With selected… (n)" menu button (new reusable `components/actions-menu.js`) listing bulk actions for the selected repositories; "Change credential…" is its first item.
- Page header carries the "+ Add Repository" button; the selection toolbar sits above the list with proper spacing.
- List rendered inside a card that scrolls horizontally when narrow.
- Edit/Delete grouped in a no-wrap flex container; URL column single-line with ellipsis and tooltip; description column width-bounded; tighter cell padding so the table fits at desktop width.

### Documentation Updates
- `docs/agents/project-manifest/gui-frontend.md`: Repositories route entry now describes the new layout, the search box and the "With selected…" menu; the components table lists the Actions Menu.
- `CHANGELOG.md`: the selection entry now names the "With selected..." menu; added a line for the list polish and filter box.

### Verification Summary
- Browser checks: Repositories list at 1280, 1024 and 390 px wide (before/after screenshots); no clipping at 1280, internal scroll at narrower widths. Actions menu: opening via click and ArrowDown, focus on first item, Escape returning focus to the trigger, no-open while nothing is selected, menu inside the viewport at 390 px. Search: URL match, case-insensitive name match, no-match state, Escape to clear, select-all on filtered rows, at 1280 and 390 px.
- Accessibility and responsive audit: Markup semantics and button focusability unchanged (native buttons/links); no motion added. Keyboard tabbing, contrast and 200% zoom were not re-walked in a dedicated pass beyond the 1024/390 px checks.
- Tests run: `npm run test:gui` (including a new search-filter test in `repositories.test.mjs`, a new `actions-menu.test.mjs`, and the updated selection tests; also the CSS guard in `__tests__/styles.info-sync.test.mjs`)
- Static analysis run: none configured for the GUI scripts.
- Result: PASS

### Interface Insights

#### Implementation Decisions
- [MEDIUM] (decision) gui/public/js/views/repositories.js: Moved "+ Add Repository" into the page header; it is the primary action and was easy to miss below long lists.
- [LOW] (decision) gui/public/css/styles.css: URL column is single-line with ellipsis and tooltip; the table scrolls inside its card below ~960px instead of wrapping URLs mid-word.

- [MEDIUM] (decision) gui/public/js/views/repositories.js: Search filters client-side by toggling `hidden` on rows; the query survives re-renders; select-all acts on visible rows only and selections of hidden rows are kept.

- [MEDIUM] (decision) gui/public/js/components/actions-menu.js: No menu component existed, so a small reusable WAI-ARIA menu-button was added; the trigger keeps `aria-disabled` plus a visible reason at zero selection and is never replaced, so focus return after the wizard still works.
- [LOW] (decision) gui/public/css/styles.css: Menu focus indicator is a real 2px outline, because the repo's CSS guard test forbids `outline: none`.

#### Follow-Up Items
- [MEDIUM] (visual-bug) gui/public/css/styles.css (nav bar): Pre-existing — at 390px the top nav overflows the viewport on every page, causing page-level horizontal scroll; collapse or wrap `.nav-links` on small screens.
- [LOW] (improvement) gui/public/js/views/repositories.js: The menu has a single action today; candidate bulk actions are enabling/disabling info sync and delete.
- [MEDIUM] (ux-friction) gui/public/js/views/repositories.js: Hidden selections still count in "Change credential… (n)"; consider showing a hidden count or clearing them when the filter changes.
- [MEDIUM] (consistency) gui/public/css/styles.css: Pico's input[type=search] and table rules override single-class selectors (oversized input, blank band under the table); a shared compact search-input class would avoid repeating the specificity fix.
- [LOW] (improvement) gui/public/js/views/repositories.js: The filter is not persisted across navigation and ignores description; add if requested.
- [MEDIUM] (ux-friction) gui/public/js/views/repositories.js: At narrow widths the Actions column scrolls out of view; consider stacked card rows below 768px or a sticky actions column.
- [LOW] (consistency) gui/public/css/styles.css: Other list views may benefit from the same card wrapper; `.table-wrapper` exists but was not reused because the container also hosts loading/empty states.

### Additional Comments
- Rework note: during the search rework a first-render exception in the filter (undefined query) was caught by the existing tests and fixed before handoff.
- The URL truncates fairly early at 1280px; if the distinguishing part of long URLs matters, widen it or drop the protocol prefix from the display text.
