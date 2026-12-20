---
type: page
content_kind: code
url: >-
  https://github.com/tomusdrw/as-lan/blob/main/.github/workflows/build.yml#L1-L37
title: .github/workflows/build.yml
site: github.com/tomusdrw/as-lan
created_at: '2026-12-14T10:22:38+01:00'
last_modified: '2026-12-14T10:22:38+01:00'
chunk_index: 0
chunk_total: 1
content_sha: 70a8ec214c3bce438fb40cc2793d1f5b996cc7a1efbfbf9bdce1fd3430a29d97
language: yaml
---
`.github/workflows/build.yml` (lines 1–37)

```yaml
name: Node.js CI

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

env:
  NODE_VERSION: 24.x

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v7
    - name: Use Node.js ${{ env.NODE_VERSION }}
      uses: actions/setup-node@v7
      with:
        node-version: ${{ env.NODE_VERSION }}
        cache: 'npm'
    - name: Install LLVM 18 and Rust toolchain
      run: sudo apt-get update -qq && sudo apt-get install -y -qq llvm-18-dev libpolly-18-dev
    - uses: dtolnay/rust-toolchain@stable
    - name: Cache wasm-pvm binary
      id: cache-wasm-pvm
      uses: actions/cache@v6
      with:
        path: ~/.cargo/bin/wasm-pvm
        key: wasm-pvm-cli-0.9.0
    - name: Install wasm-pvm-cli
      if: steps.cache-wasm-pvm.outputs.cache-hit != 'true'
      run: cargo install wasm-pvm-cli@0.9.0 --locked
    - run: npm ci
    - run: npm run qa
    - run: npm run build
    - run: npm test --if-present
```
