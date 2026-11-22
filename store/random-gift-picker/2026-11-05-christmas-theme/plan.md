## Summary

Add a built-in Christmas seasonal theme next to the Default aurora-glass theme. It is delivered as a token-only palette block plus a subtle CSS-only snowfall backdrop and a gift-wrap ribbon treatment on the cards, with the theme name translated in every supported language.

## Scope

- Register a `christmas` theme in `Config::THEMES` (dark colour scheme) and add a `theme.christmas` key to all five language files.
- Add a `[data-theme="christmas"]` block in `assets/css/app.css` declaring exactly the same custom properties as `default`, with a pine, cranberry and gold palette that keeps text, accent, link and focus contrast.
- Add decorative CSS-only snowfall behind the content, disabled under `prefers-reduced-motion`, and a ribbon look on the gift cards driven by new tokens that are neutral in `default`.
- Update the tests and documentation that enumerate the built-in themes.

## Out of Scope

- Automatic seasonal pre-selection in December, light-string header, sparkle reveal and new fonts (possible follow-ups).

> Ad-hoc plan created from a direct user request; no formal planning pass was run.
