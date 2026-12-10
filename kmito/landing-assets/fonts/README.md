# Landing fonts

All fonts are served from this site (no Google Fonts request). WOFF2 only.

| Files | Font | Source | Licence |
|---|---|---|---|
| `google-sans-flex-*.woff2` | Google Sans Flex, variable 400-900 | Google Fonts | SIL Open Font License 1.1 |
| `onest-*.woff2` | Onest, variable 400-900 (draws the Cyrillic) | Google Fonts | SIL Open Font License 1.1 |
| `jetbrains-mono-*.woff2` | JetBrains Mono 400, 500, 700 | Google Fonts | SIL Open Font License 1.1 |
| `jetbrains_mono_{regular,medium,bold}.woff2` | "Kmito JetBrains Mono", used on phones (below 900 px) | the app's font files, subset with `pyftsubset` to Latin, Cyrillic, punctuation, arrows and symbols | SIL Open Font License 1.1 |

The Google files are the subsets Google serves (latin, latin-ext, cyrillic, cyrillic-ext, symbols, math), each with its `unicode-range` in the page's `@font-face` rules, so a browser downloads only the subsets the text needs.

To refresh the Google files: request the old stylesheet URL
`https://fonts.googleapis.com/css2?family=Google+Sans+Flex:wght@400..900&family=Onest:wght@400..900&family=JetBrains+Mono:wght@400;500;700&display=swap`
with a current Chrome user agent, download the WOFF2 of those subsets and copy their `unicode-range` values into the `@font-face` rules in `landing.html`.
