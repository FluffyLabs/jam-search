---
type: page
content_kind: code
url: >-
  https://github.com/tomusdrw/anan-as/blob/main/.github/workflows/pages-deploy.yml#L1-L52
title: .github/workflows/pages-deploy.yml
site: github.com/tomusdrw/anan-as
created_at: '2026-12-04T08:57:51+01:00'
last_modified: '2026-12-04T08:57:51+01:00'
chunk_index: 0
chunk_total: 1
content_sha: e736be3cc76384041f9cc8495c557d1f84f4a5f1c43c256ceb4f5d6607838852
language: yaml
---
`.github/workflows/pages-deploy.yml` (lines 1–52)

```yaml
# Simple workflow for deploying static content to GitHub Pages
name: Deploy to Github Pages

on:
  # Runs on pushes targeting the default branch
  push:
    branches: ["main"]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# Sets the GITHUB_TOKEN permissions to allow deployment to GitHub Pages
permissions:
  contents: read
  pages: write
  id-token: write

# Allow one concurrent deployment
concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  # Single deploy job since we're just deploying
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v7
      - name: Set up Node
        uses: actions/setup-node@v7
        with:
          node-version: 22
          cache: "npm"
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build
      - name: Update version
        run: npm run update-version
      - name: Setup Pages
        uses: actions/configure-pages@v6
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: "./web"
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```
