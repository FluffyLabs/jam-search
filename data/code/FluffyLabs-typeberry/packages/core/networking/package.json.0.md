---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/networking/package.json#L1-L28
title: packages/core/networking/package.json
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: b432b9bbce6a83709ece9409b8aa934ea2a2f29fe2b6fc28407a4b455f0d0b6b
language: json
---
`packages/core/networking/package.json` (lines 1–28)

```json
{
  "name": "@typeberry/networking",
  "version": "0.11.0",
  "description": "QUIC-based p2p networking.",
  "license": "MPL-2.0",
  "author": "Fluffy Labs",
  "bin": "./bin/test.ts",
  "main": "index.ts",
  "type": "module",
  "scripts": {
    "start": "tsx ./bin/test.ts",
    "test": "tsx --test $(find . -type f -name '*.test.ts' | tr '\\n' ' ')"
  },
  "dependencies": {
    "@matrixai/logger": "4.0.3",
    "@matrixai/quic": "2.0.9",
    "@opentelemetry/api": "1.10.0",
    "@peculiar/webcrypto": "2.0.0",
    "@peculiar/x509": "3.1.0",
    "reflect-metadata": "0.2.2",
    "@typeberry/bytes": "*",
    "@typeberry/config": "*",
    "@typeberry/crypto": "*",
    "@typeberry/logger": "*",
    "@typeberry/numbers": "*",
    "@typeberry/utils": "*"
  }
}
```
