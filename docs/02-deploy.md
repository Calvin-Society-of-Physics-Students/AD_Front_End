# Put the front end online

Every merge to `main` runs the tests, then updates the live site.

```mermaid
flowchart LR
  Branch --> PR[Pull request] --> Tests
  Tests -->|pass, then review| Main[Merge to main] --> Retest[Tests again] --> Azure[Live on Azure]
```

## 1. Create the free site

1. Sign up for [Azure for Students](https://azure.microsoft.com/en-us/free/students) with your Calvin email. It needs no credit card.
2. In the [Azure portal](https://portal.azure.com), search **Static Web Apps** and select **Create**.
3. Create a resource group called `drone-project`, or pick it if you made it for the back end. Name the app `ad-front-end`.
4. Set the plan to **Free** and the deployment source to **Other**. The workflow below handles GitHub.
5. Open the finished app. Copy its URL.
6. Select **Manage deployment token** and copy the token. Treat it like a password.

If Azure rejects the region, try another. Student accounts only allow some regions.

## 2. Give GitHub the settings

In the AD_Front_End repo on GitHub, open **Settings → Secrets and variables → Actions**.

| Tab | Name | Value |
| --- | --- | --- |
| Secrets | `AZURE_STATIC_WEB_APPS_API_TOKEN` | The deployment token |
| Variables | `NEXT_PUBLIC_API_URL` | The AD_Services URL, with no `/` at the end |
| Variables | `NEXT_PUBLIC_DONATE_URL` | The official donation page. Skip it if you have none |

Anything starting with `NEXT_PUBLIC_` is visible to visitors. Never put a password there.

## 3. Add the workflow

**File: `.github/workflows/ci.yml`**

```yaml
name: CI and deploy

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test-and-deploy:
    runs-on: ubuntu-latest
    env:
      NEXT_PUBLIC_API_URL: ${{ vars.NEXT_PUBLIC_API_URL }}
      NEXT_PUBLIC_DONATE_URL: ${{ vars.NEXT_PUBLIC_DONATE_URL }}
      NEXT_PUBLIC_POSTHOG_KEY: ${{ vars.NEXT_PUBLIC_POSTHOG_KEY }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npx playwright install --with-deps chromium
      - run: npm run e2e
      - run: npm run build
      - name: Deploy (main only)
        if: github.event_name == 'push'
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          action: upload
          app_location: out
          skip_app_build: true
```

## 4. Ship it

```bash
git add .
git commit -m "Add website pages, tests, and deployment"
git push -u origin feature/pages
gh pr create --fill
gh pr checks --watch
```

Read the changes on GitHub, then merge the pull request.

**Check:** the **Actions** tab is green and your Azure URL shows the site.

## 5. Connect the two halves

In Azure, open the **ad-services** app. Set its `CORS_ORIGINS` setting to your front end URL, with no `/` at the end.

**Check:** the live Data page lists buildings. The first load can be slow because the free back end goes to sleep.

If you change a GitHub variable later, run the workflow again. The values are fixed when the site is built.

## Free limits

[Azure's Free plan](https://learn.microsoft.com/en-us/azure/static-web-apps/quotas) includes 100 GB of traffic a month and 250 MB per site. Keep large thermal images out of this repo.
