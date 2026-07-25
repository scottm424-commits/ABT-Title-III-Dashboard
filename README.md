# ABT Title III Compass Dashboard

This repository contains a standalone, interactive dashboard prepared for deployment with **GitHub Pages**.

## Files

- `index.html` — the dashboard website GitHub Pages will open.
- `TAI_Title_III_PowerBI_Dashboard_Source_Template.xlsx` — the source workbook used to create the dashboard and a workbook that can be imported through the dashboard's upload control.
- `.nojekyll` — tells GitHub Pages to serve the files as a static website without Jekyll processing.
- `404.html` — redirects invalid page requests back to the dashboard.
- `GITHUB_PAGES_SETUP.md` — step-by-step publishing instructions.

## Open locally

1. Download or clone this repository.
2. Double-click `index.html`.
3. Open it with Chrome, Edge, Firefox, or Safari.

Do not use the document-preview window in Google Drive, OneDrive, or SharePoint. Those services may display the HTML source code instead of running the dashboard.

## Publish with GitHub Pages

See [`GITHUB_PAGES_SETUP.md`](GITHUB_PAGES_SETUP.md).

## Data and privacy

The dashboard contains embedded demonstration/source-workbook data. Review the workbook and dashboard before publishing a public repository. Use a **private repository with an appropriate hosting/access approach** when institutional data should not be publicly accessible. Standard GitHub Pages sites may be publicly reachable depending on the account and repository configuration.

## Browser note

Workbook import uses the SheetJS library from a public CDN. The embedded dashboard data remains viewable without importing a workbook, but workbook upload requires internet access to load that library.

## Disclaimer

AI-generated guidance in this dashboard does not replace authorized institutional, legal, fiscal, programmatic, or grants-management review.
