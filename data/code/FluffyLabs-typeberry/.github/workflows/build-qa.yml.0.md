---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/.github/workflows/build-qa.yml#L1-L30
title: .github/workflows/build-qa.yml
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 5043a5b3d346ede23dbbae81edfe8a4cf195a6fe546dad694a2862bf532392d4
language: yaml
---
`.github/workflows/build-qa.yml` (lines 1–30)

```yaml
name: Build - Lint & Test

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  merge_group:

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [26.x]

    steps:
      - uses: actions/checkout@v7
      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node-version }}
          cache: "npm"
      - run: npm ci
      - run: npm run qa
      - run: npm test
      - run: GP_VERSION=0.7.1 npm test
      - run: GP_VERSION=0.7.2 npm test
      - run: npm run docs
```
