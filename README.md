# SEO Radar

[English](README.md) · [Español](README.es.md)

SEO data lives in separate Search Console, GA4 and SEMrush exports, so deciding what to fix first takes longer than the analysis itself. SEO Radar is a browser-based workbench that cross-references those exports, scores opportunities by impact against effort and returns a concrete action plan. It is built for site owners, in-house marketers and agencies that need a clear priority list without sending client data to a server. You load CSVs (or start with the bundled demo data), and the app detects queries losing positions, cannibalization, quick wins and on-page gaps across tabs for Data, Analysis, Recommendations, Content and Report. The result is a static, GitHub Pages-ready tool built with plain JavaScript and HTML/CSS that exports an executive Markdown report and keeps data on your machine unless you opt into AI insights.

## Quickstart

Open `index.html` with a double click. Everything is embedded, so it works even from `file://`, and demo data loads automatically on first open.

Optional local server:

```bash
cd seo-radar
npx serve .
# or: python3 -m http.server
```

Force demo data with `http://localhost:8000/index.html?demo=1`. Publish for free through GitHub Pages (branch `main`, root folder).

## What you get

| Tab | What it does |
| --- | --- |
| **Home** | Clicks, impressions, CTR and position KPIs, recoverable clicks estimate and today's priorities. |
| **Data** | Import, reload or remove datasets with automatic platform detection. |
| **Analysis** | Winning/losing queries, snippet/rank/invisible opportunities, pages with signals, cannibalization, SEMrush quick wins and gaps. |
| **Recommendations** | Impact-vs-effort scoring plus opt-in AI-written insights. |
| **Content** | Content reviewer: on-page score, actionable checklist, suggested schema and related topics from your GSC data. |
| **Report** | Exports an executive `.md` with the full analysis and action plan. |
| **Settings** | Detection thresholds and AI configuration. |

## Exporting the CSVs

- **Search Console → Performance:** Queries or Pages, choose a 28-90 day range, then **Export → CSV**. Both the current and legacy formats are supported.
- **GA4:** export the landing-page / acquisition report you want to correlate.
- **SEMrush:** export organic research or position exports as CSV.

## Stack

JavaScript · HTML · CSS · GitHub Pages. No backend. AI is optional and opt-in.

[Leer en español](README.es.md)
