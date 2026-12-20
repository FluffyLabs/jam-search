---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/.github/workflows/utils-benchmarks.yml#L1-L45
title: .github/workflows/utils-benchmarks.yml
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 0
chunk_total: 1
content_sha: 47e2a73ec5b5a81eb5b0c2ca1983df11e0e6e9f2ae24c6e814e337b9ce7a9ea7
language: yaml
---
`.github/workflows/utils-benchmarks.yml` (lines 1–45)

```yaml
# Run all benchmarks and compare the results.

name: Utils - Benchmarks

on:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  benchmarks:
    runs-on: [self-hosted, benchmarks]

    strategy:
      matrix:
        node-version: [26.x]

    steps:
      - uses: actions/checkout@v6
      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v6
        with:
          node-version: ${{ matrix.node-version }}
          cache: "npm"
      - run: npm ci
      - name: Benchmarks run
        uses: nick-fields/retry@v4
        with:
          timeout_minutes: 30
          max_attempts: 3
          command: npm start -w @typeberry/benchmark
      - name: Display results
        if: always()
        run: cat ./dist/benchmarks/results.txt
      - name: Upload new transaction log
        if: failure()
        uses: actions/upload-artifact@v7
        with:
          path: |
            ./benchmarks/*/output
            ./dist/benchmarks/results.json
            ./dist/benchmarks/results.txt
          name: benchmark-results
```
