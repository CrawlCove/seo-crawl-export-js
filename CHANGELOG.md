# Changelog

## 1.2.1, 2026-12-26

- A noindex is read as Google reads it: `none` counts, `max-image-preview: none` does
  not, and neither does an `X-Robots-Tag` rule for another crawler (`otherbot: noindex`).

## 1.2.0, 2026-12-25

- A crawl read from the app's CSV keeps every column. The app's CSV has grown
  from 29 columns to 41, plus custom search, extraction and Search Console
  columns; `fromCsv` read the 29 it knew and `toCsv` dropped the rest without
  saying so. `toCsv` now writes them all back in the order they came.
- New `extraColumns(page)`: the CSV-only cells by header name (`Inlinks`, `H1`,
  `Schema types`, `In sitemap` and so on). They stay out of `JSON.stringify`,
  so the JSON still validates against the spec.
- `toCsv` guards the same formula cells as the app: a formula behind a leading
  space and the full-width `=`, `+`, `-` and `@` forms are now prefixed too.
- `toCsv` no longer ends with a line break, as in the app's own file.

## 1.1.0, 2026-11-20

- `duplicate-title` (and `duplicateTitles()`) only compare pages that compete in
  search: a 200 page that did not redirect, is not noindex and does not
  canonicalise to another URL. A `?sort=` variant whose canonical is the
  category, a noindex copy or `/blog` redirecting to `/blog/` no longer reads
  as a duplicate. New exports `competesInSearch()` and `canonicalizesElsewhere()`.
  Same rule as seo-mcp-server 1.1.0 and seo-audit-google-sheets 1.1.0, so the
  three still agree.

## 1.0.0 — 2026-09-29

Initial release.

- `parseExport` / `Crawl.from` / `readExport`: JSON (crawlcove-export-spec
  1.0.0), CSV (the app's 29-column export) or a parsed object.
- `Crawl` helpers: `summary`, `where`, `pagesWithStatus`, `indexablePages`,
  `issues`, `issuesByPage`, `duplicateTitles`, `page`, `toCsv`, `toJSON`.
- `toCsv` / `fromCsv` round-trip, formula-safe, matching the desktop app.
- Issue rules identical to crawlcove-mcp and crawlcove-sheets. 10 tests,
  including a schema check of the CSV round-trip with the spec's validator.
