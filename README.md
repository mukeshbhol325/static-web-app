# Azure Static Web App Demo

This is a no-framework practice project for Azure Static Web Apps.

## Files

- `index.html`: the whole website
- No build command is required.

## Azure portal build settings

When creating the Static Web App, choose **Custom** as the build preset and use:

| Setting | Value |
| --- | --- |
| App location | `/` |
| API location | Leave blank |
| Output location | Leave blank |

After Azure creates the app, it adds a GitHub Actions workflow. Every push to `main` deploys the production site.
