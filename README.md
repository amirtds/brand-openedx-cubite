# @cubite/brand-openedx

Cubite brand package for Open edX micro-frontends. Drop-in replacement for
[`@openedx/brand-openedx`](https://github.com/openedx/brand-openedx).

Provides Paragon SCSS variable overrides (emerald accent, slate neutrals,
Inter typography) plus logos and favicons consumed at MFE build time.

## What is this?

Every Open edX MFE imports a brand package at build time via the
`@openedx/brand` alias. The brand package exports:

- `paragon/_variables.scss` — Bootstrap/Paragon variable overrides
- `paragon/_overrides.scss` — component-level CSS overrides
- `paragon/_fonts.scss` — `@font-face` and CSS custom properties
- `logo.svg`, `logo-white.svg`, `logo-trademark.svg`
- `favicon.ico`, `apple-touch-icon.png`

## Installation

In an MFE Dockerfile (or via `tutor-contrib-cubite`):

```dockerfile
RUN npm install '@openedx/brand@npm:@cubite/brand-openedx@^1.0.0'
```

The Tutor plugin `tutor-contrib-cubite` wires this into every MFE
automatically via the `mfe-dockerfile-post-npm-install` patch.

## Design tokens

| Token         | Value                                         |
|---------------|-----------------------------------------------|
| Accent        | Emerald `#10B981` (hover `#059669`)           |
| Neutrals      | Slate (`#F8FAFC` → `#0F172A`)                 |
| Typography    | Inter (variable), JetBrains Mono              |
| Radius        | 4 / 8 / 12 / 16 px                            |
| Spacing base  | 4px                                            |
| Focus ring    | 2px emerald @ 40% opacity, 2px offset         |

## Local development

```bash
git clone <this repo>
cd brand-openedx-cubite
# Link locally into an MFE:
npm link
cd ../frontend-app-learning
npm link @cubite/brand-openedx
```

## License

Apache-2.0
