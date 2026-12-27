---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/.github/workflows/e2e-jam.yml#L1-L28
title: .github/workflows/e2e-jam.yml
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: d3140dcbc51d950c58115eaab2d749cb439e5076a1b8df2d7bbb3eaad8a2e705
language: yaml
---
`.github/workflows/e2e-jam.yml` (lines 1–28)

```yaml
name: E2E - @typeberry/jam

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  merge_group:

jobs:
  jam-e2e:
    runs-on: ubuntu-latest
    timeout-minutes: 10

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
      - name: Run JAM dev mode E2E test
        run: npm run test:e2e -w @typeberry/jam
```
