# Reviewer Desk Pro – Annotation Quality Workspace

A lightweight, browser-based reviewer workspace built from the supplied annotation guidelines. Designed for GitHub Pages. No build step, package installation, backend, or external dependency is required.

## Features

- Rule Finder for all 16 scored rules across five modules.
- Issue-tag decision reference for the five supplied tags.
- Daily review checklist with browser-local progress persistence.
- Quality calculator for clean-tote percentage and reviewer thresholds.
- Feedback builder with rule severity and correction prefilled.
- Review log with task and annotator references, severity, search, filters, and CSV export.
- Annotator analytics based on logged findings (not a substitute for the official clean-tote quality calculation).
- JSON backup and restore for locally saved review entries.

## Run locally

Open `index.html` in a modern browser. The app works as a static website.

## Deploy with GitHub Pages

1. Create a GitHub repository named `reviewer-desk-pro` under your account.
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for GitHub Pages to publish the site. The expected URL format is `https://YOUR-USERNAME.github.io/reviewer-desk-pro/`.

## Data and privacy

Review entries and checklist state are stored in the browser's `localStorage` on the device where the site is used. GitHub Pages does not receive or synchronize this data. Use **Backup JSON** regularly to export review entries. Restoring a backup merges its entries with the entries already stored in that browser. Avoid entering confidential personal or client data into a public website.

## Important quality interpretation

- A tote is clean when it has no Critical and no Major errors. Minor errors do not prevent a tote from being clean.
- Production ready requires at least 95% quality and zero Critical errors.
- Any Critical error or quality below 95% triggers full review. A second Critical within 10 tasks, or quality below 85%, triggers training.
- EDGE-04 is included in EDGE-03 and is not a separate rule.
- Annotator analytics count the findings entered in this tool. They do not calculate an official annotator score unless the correct reviewed-tote and clean-tote denominators are separately supplied.

## Disclaimer

This is an independent reviewer aid based on the guidelines supplied by the user. If client instructions change, update the rule reference before relying on it for production reviews.
