## Summary

The name buttons on the person list ("Who are you?"), the first screen participants see after the welcome step, all look alike: the same translucent glass pill in the same neutral tint. This change gives each name button its own hue, assigned automatically from its position in the list, so neighbouring buttons are easy to tell apart in any theme.

## Scope

- Tint each `.person-button` with a hue cycled by list position using CSS only, so it works without JavaScript and for any number of persons.
- Add a small solid colour dot before the name as a crisp accent.
- Drive lightness, chroma and tint strength through theme tokens declared in every `[data-theme]` block, so any theme controls how the colours sit on its glass; no colour literal in component rules.
- Keep hover, focus, active, wobble and reduced-motion behaviour, text contrast of at least 4.5:1, and a graceful fallback where `oklch()` or `color-mix()` is unsupported.
- Update the tests and documentation that enumerate the theme tokens or describe the person list.

## Out of Scope

- Colours that stay fixed per person across list changes (they follow list order), changes to the language and theme choice pills on the welcome step, and any markup or JavaScript change.

> Ad-hoc plan created from a direct user request; no formal planning pass was run.
