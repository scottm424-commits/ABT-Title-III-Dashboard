# Publish ABT Title III Compass with GitHub Pages

## Before publishing

1. Review the dashboard and workbook for confidential, personally identifiable, student, employee, financial, or institution-restricted information.
2. Decide whether the site may be public. A normal GitHub Pages deployment can be accessible to anyone with the URL.
3. Keep `index.html` at the repository root.

## Method A: Upload through the GitHub website

1. Sign in to GitHub.
2. Select **New repository**.
3. Name it, for example, `abt-titleiii-compass`.
4. Choose the repository visibility appropriate for your organization.
5. Do not initialize it with another README because this package already includes one.
6. Select **Create repository**.
7. On the repository page, select **uploading an existing file**.
8. Extract the downloaded ZIP on your desktop.
9. Upload **all extracted files**, not the ZIP itself:
   - `index.html`
   - `404.html`
   - `.nojekyll`
   - `README.md`
   - `GITHUB_PAGES_SETUP.md`
   - `TAI_Title_III_PowerBI_Dashboard_Source_Template.xlsx`
10. Enter a commit message such as `Publish ABT Title III Compass dashboard`.
11. Select **Commit changes**.

## Enable GitHub Pages

1. Open the repository's **Settings** tab.
2. In the left menu, select **Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Set **Branch** to `main` and the folder to `/ (root)`.
5. Select **Save**.
6. Wait a few minutes for deployment.
7. GitHub will display the site URL on the Pages settings screen. It will normally resemble:

   `https://YOUR-USERNAME.github.io/abt-titleiii-compass/`

## Update the dashboard later

1. Open the repository.
2. Open `index.html`.
3. Select the edit or replace-file option.
4. Commit the replacement to the `main` branch.
5. GitHub Pages will redeploy automatically.

## Troubleshooting

### The site shows source code
You opened the HTML file in a document previewer. Use the GitHub Pages website URL, not the repository file-preview URL.

### The site returns 404
Confirm that:
- the file is named exactly `index.html`;
- `index.html` is in the repository root;
- Pages is configured for `main` and `/ (root)`;
- the latest deployment completed successfully.

### Workbook upload does not work
The browser must be online so the SheetJS library can load from its CDN. The dashboard's embedded data should still display.

### Others cannot view the site
Check repository and organization policies. GitHub Pages access behavior depends on the GitHub plan, repository visibility, and organizational restrictions.

### Data should not be public
Do not publish sensitive institutional data to a public Pages site. Use an approved authenticated hosting environment or publish a sanitized demonstration dataset.
