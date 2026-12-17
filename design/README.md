# Design tokens

The Tuna Republik design system as code. The full reference (brand book, component guidelines, live previews, logo, icons and mascots) is the design system artifact: https://claude.ai/artifact/Ta1FgZWAWe9eVQ3cGAjZLj

| File | What |
|---|---|
| `tokens.json` | the source: colours (light and dark), type, spacing, radius, shadow and size, each with a usage note |
| `tokens.css` | the same tokens as CSS custom properties, plus `.text-*` classes for the type styles. Generated from `tokens.json`. |

The tokens were taken from the app's stylesheet at patch level 464 and mostly keep the names the app already uses (`--brand`, `--ink2`, `--ring`, …). Three colours are darker than in the app so text stays readable: `--muted` (#898781 → #73726c), `--warn` (#9a6700 → #8a5c00) and `--sky-on` (#2a78d6 → #2a6fcf). `--brand-text` gets a dark-mode value (#f6b985).

These files are a reference: the live app does not load them, and `deploy.py` does not upload this folder. To use a token in the app, copy its value into a patch.
