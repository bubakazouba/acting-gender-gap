# acting-gender-gap

Data dashboard: gender gap in acting careers, built from verified primary sources.

Live: **https://bubakazouba.github.io/acting-gender-gap/**

## What this is

Every number on the dashboard is sourced from a published report. No simulated, estimated, or interpolated values. Source flags (secondary, unverified, abstract-only) are visible inline.

Sources include:
- UCLA Hollywood Diversity Report 2025 (Theatrical Film, data year 2024)
- USC Annenberg Inclusion Initiative, Inequality in 1,800 Popular Films (Aug 2025, 2007-2024 longitudinal)
- Stephen Follows (journalist/analyst, IMDb 1949-2019)
- Geena Davis Institute Film Study 2024
- TIME / TIME Labs 2015 (peak career age data)
- Sanchez, Navarro Paniagua & Heywood (2019), Journal of Cultural Economics (pay gap)
- Lincoln & Allen 2004, Sociological Forum (abstract only)

## Structure

- `index.html` - full dashboard, single file, Chart.js (CDN)
- `data.json` - underlying data with source URLs, machine-readable
- `README.md` - this file

Built 2026-05-07. No build step required - pure static HTML/CSS/JS.
