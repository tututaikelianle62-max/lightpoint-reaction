# WebStorm Inspection Report — LIGHTPOINT REACTION

- Tool: JetBrains WebStorm 2026.3.1 (build WS-263.8311.213)
- Command: `webstorm.sh inspect <project> -e <out> -format json -v1` (headless, Project Default profile)
- Scope: `index.html` + `README.md`
- Result: 29 findings, 0 errors (27 warnings, 1 weak warning, 1 style suggestion)

| Inspection | Count | Notes |
|---|---|---|
| JSUnusedGlobalSymbols | 15 | `window.__game` self-test hooks and test-only helpers |
| JSJQueryEfficiency | 6 | `$` is a local helper, not jQuery |
| CssUnusedSymbol | 2 | classes applied dynamically from JavaScript |
| MarkdownUnresolvedFileReference | 2 | screenshot links, images not in inspect copy |
| CssRedundantUnit | 1 | cosmetic |
| HtmlFormInputWithoutLabel | 1 | leaderboard name input, placeholder-labelled |
| JSUnresolvedReference | 1 | vendor-prefixed API |
| GrazieStyle | 1 | British spelling suggestion |

All findings reviewed; no real bugs found.
