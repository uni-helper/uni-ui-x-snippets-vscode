# @uni-helper/uni-ui-x-snippets-vscode

VSCode extension providing uni-ui x component snippets (`prefix` + `body` pairs) for uni-app x. There is no runtime extension code. The artifact is one hand-maintained snippet JSON file plus wiring in `package.json`, a hand-written Chinese README whose table mirrors those snippets, and a test suite that keeps the two in sync.

## Project

- **Language/runtime:** no app source, one snippet JSON file and configuration only. Dev pins Node 26 via `.node-version`. Published `engines` are consumer-facing: `vscode ^1.40.0` (minimum VSCode) and `node >=18`.
- **Toolchain:** npm 12.2.1 (pinned via `packageManager`), ultracite (a zero-config Biome preset) for lint/format, Node's built-in test runner (`node --test`), bumpp (release). `vsce` and `ovsx` are not installed locally; the release workflow fetches them with `vpx`.
- **Artifact:** the VSIX ships `snippets/`, `LICENSE`, `logo.png` (`files` + `icon`). Published to both the VSCode Marketplace and OpenVSX under publisher `uni-helper`.

## Commands

```bash
npm install
npm run test      # node --test: snippet shape, duplicate prefixes/bodies, README sync
npm run check     # ultracite check
npm run fix       # ultracite fix
npm run release   # bumpp: bumps version, commits, tags, pushes; the tag triggers .github/workflows/release.yml
```

CI (`.github/workflows/ci.yml`) runs `vpr check` and `vpr test` via `voidzero-dev/setup-vp` on Node 22/24/26 × ubuntu/macos/windows.

The release workflow publishes with `vpx @vscode/vsce publish --oidc` (OIDC trusted publishing, hence `id-token: write`) and `vpx ovsx publish` (`OVSX_PAT`), then creates the GitHub Release with changelogithub. There is no `VSCE_PAT` secret.

## Architecture

| File                                    | Role                                                                                                                                |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `snippets/vue-html.json`                | 32 uni-ui x component snippets (`<uni-badge-view>`, `<uni-forms>`, …), served to `vue-html` / `vue` / `uvue` / `html`               |
| `package.json` → `contributes.snippets` | Maps the one snippet file to all four language IDs, including the uni-app x `uvue` language                                         |
| `README.md`                             | Chinese user docs; the `## UVUE` table holds one row per snippet                                                                    |
| `tests/helpers.mjs`                     | Loads the snippet file and parses README table rows                                                                                 |
| `tests/snippets.test.mjs`               | Snippet shape, doc-linked descriptions, duplicate prefixes, duplicate bodies                                                        |
| `tests/readme.test.mjs`                 | Every README row matches a snippet's prefixes and description                                                                       |
| `.agents/skills/bump-snippets/SKILL.md` | Agent workflow for re-checking snippets against the official uni-ui x docs                                                          |
| `logo.svg` / `banner.svg` / `logo.png`  | Family brand assets; `logo.png` is the 800×800 transparent Chrome-headless render of `logo.svg` and doubles as the marketplace icon |

### Snippet shape conventions

`snippets/vue-html.json` is the single source of truth. The extension serves it directly and the README table mirrors it:

- `prefix` is an array with four aliases per component: `uni-x`, `<uni-x>`, `UniX`, `<UniX>`. Shorter aliases like `uBadge` are deliberately absent to stay distinguishable from uview-ui.
- `body` is an array of lines, indented with literal tabs, using `$1`…`$n` tabstops ending in `$0`.
- Top-level keys are human-readable Chinese labels (`uni-ui-x badge-view`, `uni-ui-x forms`).
- `description` follows the pattern `……。更多信息查看 <官方文档 URL>。`; the tests reject anything else. Doc links point at the uni-app x uni-ui x component page without `.html`.
- Component events use the emitted event name from the official docs. Props use kebab-case in templates.
- When adding or changing a snippet, update the matching README row in the same change. `npm run test` fails when the table drifts.
- The snippet content is checked against the official docs by the `bump-snippets` skill: it walks the component index, follows the doc links, and requires `npm run test` plus `npm run check` afterwards.

## Conventions

- **Lint/format:** ultracite (Biome) via `npm run check` / `npm run fix`; `biome.jsonc` adds a `!banner.svg` exclusion, because the hand-drawn SVG must not be reformatted. Biome also formats the snippet JSON, so long `prefix` arrays wrap. `.editorconfig` enforces 2-space indent, LF, UTF-8 (Markdown keeps trailing whitespace).
- **Marketplace README restriction:** images ending `.svg` throw in `vsce package` unless the host is on vsce's trusted SVG list (`img.shields.io` and `vsmarketplacebadges.dev` are; `cdn.jsdelivr.net` and `deepwiki.com` are not), so the README logo stays PNG and there is no DeepWiki badge.
- **Content language:** snippet keys and descriptions are Simplified Chinese, following the official uni-ui x docs; README, CONTRIBUTING and CHANGELOG are Simplified Chinese, while this file stays English.
- **Branches/commits:** `feat/xxx`, `fix/xxx`, `docs/xxx`; Conventional Commits.
