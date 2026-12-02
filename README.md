# BIMfabrik UI System

A restrained, content-first design system for BIMfabrik applications: dashboards, editorial pages, GIS/map workspaces, and real-estate project interfaces.

## Shared CSS package

The repository publishes `@bimfabrik/ui-theme` through GitHub Packages. It contains shared light/dark tokens and base styles.

Install it in a consuming application:

```bash
npm install @bimfabrik/ui-theme
```

Add this to the application's `.npmrc` when installing from GitHub Packages:

```ini
@bimfabrik:registry=https://npm.pkg.github.com
```

Then import the complete theme once in the application's global stylesheet or root layout:

```css
@import "@bimfabrik/ui-theme";
```

Or import only part of it:

```css
@import "@bimfabrik/ui-theme/tokens.css";
@import "@bimfabrik/ui-theme/base.css";
@import "@bimfabrik/ui-theme/components.css";
```

Dark mode works with either `.dark` or `data-theme="dark"` on an ancestor, normally the `html` element.

Applications receive style changes after the package version is updated, installed, and redeployed. Dependabot or Renovate can automate those update pull requests.

## Publishing the CSS package

1. Update the version in `package.json`.
2. Commit the token or base-style changes.
3. Create and publish a GitHub release.
4. The `Publish CSS package` workflow publishes the package to GitHub Packages.

Validate the package contents locally with:

```bash
npm run package:check
```

Only the `styles/` directory is included in the published package.

## Install registry components directly from GitHub

```bash
npx shadcn@latest add BIMfabrik/ui-system/bimfabrik-theme
npx shadcn@latest add BIMfabrik/ui-system/theme-provider
npx shadcn@latest add BIMfabrik/ui-system/theme-toggle
npx shadcn@latest add BIMfabrik/ui-system/page-header
```

The public GitHub repository is the shadcn registry. It does not require a separate registry server.

### Theme toggle variants

The compact animated sun/moon control is the default and is intended for application headers:

```tsx
<ThemeToggle />
```

Use the segmented variant where users need an explicit System, Light and Dark selector:

```tsx
<ThemeToggle variant="segmented" />
```

## Inspect and validate

```bash
npx shadcn@latest list BIMfabrik/ui-system
npx shadcn@latest view BIMfabrik/ui-system/page-header
npx shadcn@latest registry validate BIMfabrik/ui-system
```

Use `--dry-run`, `--diff`, or `--view` with `shadcn add` to review changes before installation.

## Local development

```bash
npm install
npm run registry:build
npm run typecheck
npm run lint
npm run build
npm run package:check
npm run dev
```

## Registry items

- `bimfabrik-theme` — semantic light/dark design tokens
- `theme-provider` — system/light/dark theme provider
- `theme-toggle` — compact icon toggle with an optional three-state segmented variant
- `page-header` — compact application page heading
- `app-shell` — responsive workspace shell
- `source-note` — source and data-status metadata
- `map-toolbar` — compact GIS/map action toolbar
- `workspace-primitives` — panels, metrics, statuses, segmented controls and data states

See `docs/DESIGN_SYSTEM.md` and `AGENTS.md` before adding or changing components.

## Cross-platform corporate design automation

The existing CSS/shadcn package remains the web design authority. A portable identity
layer now supports ZREE's actual corporate colors and generates **managed design tokens**
for React/web, SwiftUI and Unity (C#/USS). The consumer's app/UI code stays owned
by its repository.

Start with:

```bash
python3 scripts/designctl.py init --root ../your-app --name 'Your app' --brand zree --platform unity --surface game
python3 scripts/designctl.py sync --root ../your-app --check
```

The other supported adapters are `--platform swiftui` and `--platform web`; use
`--surface product-site --platform web` for an editable sales/support page
starter. Consult [Unified design automation](docs/UNIFIED_DESIGN_AUTOMATION.md)
for natural-language creation/redesign workflows, Apple design requirements,
game HUD integration, safety constraints and versioned cross-repo update PRs.

Godot generation and consumer sync are retired. Existing Godot configs are
rejected before any files are written. Preserve legacy game source when
migrating the actual game to Unity; changing the config does not convert scenes.

**Important:** generated tokens do not automatically replace existing game
prefabs, native Xcode views or website product content. Enroll and bind each
consumer once, then release-triggered sync PRs can keep shared styling current.

## Unity: reusable native game UI

The source of truth for ZREE Unity UI components is the versioned UPM package
[`unity/com.zree.ui`](unity/com.zree.ui/README.md). Install it from a pinned Git
tag via `?path=/unity/com.zree.ui#zree-ui-vX.Y.Z`. It provides shared UI Toolkit
settings factories, UXML/USS classes, tokens and a design validator. Token output
is generated from `design/zree.json` with:

```bash
python3 scripts/export_unity_package.py --check
python3 -m unittest discover -s tests -p 'test_*.py' -v
```

Unity Assistant uses each game's checked-in Custom Instructions asset; the gameplay
repository owns its own Unity ProjectSettings GUID and runtime bindings. See
[`docs/UNIFIED_DESIGN_AUTOMATION.md`](docs/UNIFIED_DESIGN_AUTOMATION.md).
