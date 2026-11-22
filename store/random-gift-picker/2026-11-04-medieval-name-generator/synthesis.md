# Synthesis: Medieval Name Generator

### Outcome Summary

A second card-name generator that pairs a medieval European first name with a medieval surname now sits beside the fantasy generator, which stays the default. Participants pick the generator as a third preference next to language and theme, in the welcome step or the meta-navigation, and it is stored in a three-part `gp_prefs` cookie that still reads the old two-part form. Each stored card layout records its generator, so a switch re-rolls the names while the colours and card count stay. All 14 work packages passed every stage and the final suite ran 265 tests with no failures; the only item not re-run independently was the 320px browser measurement, which rests on the Developer's recorded evidence.

### Metrics

| Measure | Result |
|---|---|
| Work packages | 14 of 14 COMPLETE, all stages PASS (`wps_missing_stages`: 0) |
| Final suite (WP-014 QA and code review) | 265 tests, 42,627 assertions, 0 failures |
| Baseline (base commit 2894fc5, temporary worktree) | all passing; no new failures on the final tree |
| Suite growth | 189 tests (WP-001) to 265 tests (WP-014) |
| Security audits | 4 (WP-007, WP-010, WP-011, WP-013), 0 issues; `composer audit` clean, no dependency changes |
| Code review | 0 blocking, 0 fix-forward findings across all WPs; 1 documentation-forward item (resolved) |
| Coverage percentage | not recorded; no coverage tool configured |
| Static analysis | none configured (`composer` scripts: `serve`, `test`) |

Interim failures: WP-007, WP-008 and WP-009 finished with 6, then 1, planned failing assertions (two-part cookie expectations in `PreferencesEndpointTest` and `WelcomePageTest` L133). WP-010 and WP-011 resolved them; none remained at the end.

### Strategic Recommendations

- **One registry for generators.** `NameGeneratorType` is the cookie allowlist, storage tag, translation key and factory. `NameGeneratorContractTest` runs over `cases()`, and a scan test fails if any other file names a specific generator. A third generator costs the four edits listed in the README section "Adding a name generator".
- **Characterization oracle before refactoring.** WP-001 pinned the fantasy generator's seeded output as literals before WP-003 extracted `ParticipantNameFilter`. The refactor then proved behaviour-neutral without regenerating any expected value.
- **Read-tolerant, write-canonical storage.** Legacy list-shaped layouts and two-part cookies are accepted on read and rewritten in the new shape on the next save, so no migration step was needed. `LEGACY_GENERATOR` is pinned equal to `Fantasy` by a test.
- **Single validation path.** `Preferences::create()` serves the cookie read and the POST endpoint. The cookie is rebuilt from allowlisted codes, so no client bytes reach `Set-Cookie`. The security audits confirmed this.
- **Required generator argument on `layoutFor()`.** It has no default, so no caller can forget to pass the participant's generator. A generator switch keeps colours and only re-rolls names.
- **Shared page variables.** `AppContext::pageVariables()` replaced four hand-built arrays, so the generator keys reach every participant page from one place. The error page still falls back safely because the call sits inside the existing try/catch.
- **Generator-neutral card label.** `card-name-long` is set from the word count in the template, so the template never names a generator. A tripwire test pins the pool limits (12-character words, 26-character names) and points to `app.css`.
- **Plan sequencing worked.** Planned interim test failures were recorded in handoff notes and assigned to named later WPs, so reviewers did not attribute them to the wrong WP.

### Code Insights

**Developer**
- WP-004: pools are typed PHP constants guarded by a parity test (`docs/` is not deployed). First names are drawn before surnames from one random source, so seeded output depends on that order.
- WP-004: the short regional block in the first-name file is Portuguese feminine, so the sources text now says 239 entries; no entry was added to restore 240.
- WP-007: `Preferences::create()` treats a null generator as the default but rejects an explicit empty or non-string value.
- WP-008: legacy shape is detected with `array_is_list()`; an empty legacy entry always regenerates because the card count never matches.
- WP-010: no special handling for a repeated `generator` field; PHP's last-value rule applies, as for `lang` and `theme`.
- WP-012, WP-014: three near-identical menus in `meta-nav.php`; `PickPageTest`, `PreferencesEndpointTest` and `ApiEndpointTest` each define their own POST, cookie and draw helpers.
- WP-005: the independence-from-draw reflection check now exists in three test classes.

**QA**
- WP-004: a participant "Adam Baker" does not exclude pool entries "Adam" or "Baker" (whole-entry rule). The Reviewer confirmed this is the approved design; the joined card "Adam Baker" can still be drawn, rarely.
- WP-005: the no-other-file-names-a-generator scan matches only quoted codes and `NameGeneratorType::<Case>`.
- WP-006: below about 256 px of effective width, 9 to 12 character words wrap mid-word (still unclipped); no automated rendered-fit test exists.
- WP-009: the `+` array merge for page variables silently drops colliding keys; no collision exists today.
- WP-010: the refused-origin cases of `testPreferencesPostRequiresSameOrigin` post no `generator` field.
- WP-011, WP-013: live link rewriting in `app.js` has no automated JS test; the generator pattern `/^[a-z]+$/` needs widening if a code ever contains digits or hyphens.
- WP-014: the 320px walk-through was not re-run by QA.
- WP-008: the full suite takes about 82 s, mostly the HTTP and concurrency tests.

**Security Auditor**
- No findings of Critical, High or Medium severity in WP-007, WP-010, WP-011 or WP-013. Low and info notes: refusals are silent with no logging (A09), and the `X-Powered-By`/`Server` banner exposure is server configuration, not code.

**Reviewer**
- WP-003 and WP-004: the participant-rule docblock wording differs between `NameGenerator` ("collide"), `CardNameGenerator` ("no part equal") and `MedievalNameGenerator` ("whole participant name"); the `NameGenerator` contract text should be made generator-neutral.
- WP-005: the scan test uses an extension skip list rather than an allowlist.
- WP-010: a fourth preference should move the per-field flags into a `Preferences` helper.
- WP-012: extract a shared menu partial or helper (rated medium).
- WP-008, WP-009, WP-010, WP-013: gold nuggets as listed in Strategic Recommendations.

**Documentation**
- Several stale README passages were left for the owning WPs and then resolved (the `layouts.json` row, welcome step, meta-nav, `app.js` section). SC43 step 5 in `docs/references/usage-scenarios.md` now names only "Messerschmid".

### Deferred & Follow-Up Items

**Deferred**

| Source | Agent | Item | Priority |
|---|---|---|---|
| Plan | Planner | Human Action 2: native-speaker skim of the `fr`, `de`, `cs` and `es` strings for `generator.*`, `nav.generator` and `welcome.generator` | stated as after the run |
| WP-004 | Reviewer | Make the `NameGenerator` docblock generator-neutral (it says "collide") | low |
| WP-004 | Developer | Move the negative-count guard into the `NameGenerator` contract if a third generator appears | low |
| WP-005 | Developer, Reviewer | Trim the duplicated independence-from-draw checks in the per-generator tests; allowlist text extensions in the scan test | low |
| WP-009 | QA, Reviewer | Add a test that page keys never collide with shared keys, or use a `PageVariables` value object if the set grows | low |
| WP-010 | QA, Reviewer | Add a `generator` field to the refused-origin cases of `testPreferencesPostRequiresSameOrigin` | low |
| WP-010 | Developer, Reviewer | Extract a `Preferences::fromPost()` helper when a fourth preference arrives | low |
| WP-012 | Developer, QA, Reviewer | Extract a shared meta-menu partial for the three duplicated menus | medium (reviewer), not blocking |
| WP-014 | Developer, QA, Reviewer | Move same-origin POST, `Set-Cookie` pair and draw helpers into `HttpTestCase` | low |
| WP-014 | Reviewer | Remove the dead `if ($name !== 'Anna')` guard in the revisit test | low |
| WP-008 | QA | Add tests for an empty legacy entry (`[]`) and `"layouts": null` | low |
| WP-001 | QA | State in the failure message of `testSeededOutputIsPinned` that a mismatch is a code defect | low |
| WP-002 | QA | Add assertions that new translation keys are non-empty and that `welcome.intro` changed | low |
| WP-005 | Documentation | Drop the hard-coded pool entry counts from the README "Medieval generator" subsection | low |

**Out-of-scope**

| Source | Agent | Item |
|---|---|---|
| WP-011, WP-013 | Security Auditor | Silent refusal logging (A09) and server banner hardening are outside this plan |
| WP-006 | QA | Automated rendered-fit test and fit below 320px effective width; the plan relied on manual browser measurement |
| WP-013 | Developer | No JavaScript test harness exists; the welcome script is checked structurally and by hand |
| Project | Reviewer | `ledger_get_next_action` kept returning `RUN_REVIEW` for WP-001, which is COMPLETE and has no code-review stage; `ledger_begin_work` rejected it. This is a ledger tooling defect (see the project comment), not project work |

### Next Steps

- Run Human Action 2: have native speakers skim the new strings in `fr`, `de`, `cs` and `es`.
- Do the small cleanups as one batch: neutral `NameGenerator` docblock wording, a shared `HttpTestCase` helper for POST/cookie/draw, the meta-menu partial, and the missing edge-case tests (origin refusal with `generator`, empty legacy layout entry).
- Re-run the 320px walk-through independently (SC43) if the pools change; the tripwire test only guards word and name lengths.
- Consider a `Preferences::fromPost()` helper before any fourth preference is added.
- Fix the ledger routing defect where a COMPLETE WP without a code-review stage is still returned as `RUN_REVIEW`.
