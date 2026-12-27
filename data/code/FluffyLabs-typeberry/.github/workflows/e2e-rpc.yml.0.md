---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/.github/workflows/e2e-rpc.yml#L1-L42
title: .github/workflows/e2e-rpc.yml
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 1d670bda6ff4a4fa5fbfc5417886792bafb308da7e1bd9c5a9e0d552d5fdbd3a
language: yaml
---
`.github/workflows/e2e-rpc.yml` (lines 1–42)

```yaml
name: QA - @typeberry/rpc

on:
  workflow_dispatch:
  pull_request:
    branches: ["main"]
  merge_group:

env:
  TEST_VECTORS_REF: ffffffffffffffffffffffffffffffffffffffff # it is loaded in scripts/load-test-ref.sh

jobs:
  e2e:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [26.x]

    steps:
      - uses: actions/checkout@v7
      - name: Load test ref
        run: .github/scripts/load-test-ref.sh
      - name: Checkout JAM test vectors
        uses: actions/checkout@v7
        with:
          repository: fluffylabs/test-vectors
          path: "./test-vectors"
          ref: ${{ env.TEST_VECTORS_REF }}
      - name: Fetch only required submodule (w3f-davxy_072)
        working-directory: ./test-vectors
        run: |
          sed -i 's|git@github.com:|https://github.com/|g' .gitmodules
          git submodule sync w3f-davxy_072
          git submodule update --init --depth 1 w3f-davxy_072
      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node-version }}
          cache: "npm"
      - run: npm ci
      - run: npm run test:e2e -w @typeberry/rpc
```
