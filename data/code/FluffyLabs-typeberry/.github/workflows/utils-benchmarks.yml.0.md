---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/.github/workflows/utils-benchmarks.yml#L1-L45
title: .github/workflows/utils-benchmarks.yml
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 45603664c331d65c7d2f18be54a82c7fbd648838a8d7077488d4151e82b9bd8c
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
      - uses: actions/checkout@v7
      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v7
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
