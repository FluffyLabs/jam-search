---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/networking-offline/package.json#L1-L26
title: packages/jam/networking-offline/package.json
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: f20143f4b1c2ece240a024a47211281a6ebe6d2363da1f9edd932ff1fa841d10
language: json
---
`packages/jam/networking-offline/package.json` (lines 1–26)

```json
{
  "name": "@typeberry/networking-offline",
  "version": "0.11.0",
  "description": "Programmatically controlled offline JAM networking implementation.",
  "main": "index.ts",
  "dependencies": {
    "@typeberry/block": "*",
    "@typeberry/bytes": "*",
    "@typeberry/comms-authorship-network": "*",
    "@typeberry/hash": "*",
    "@typeberry/jam-network": "*",
    "@typeberry/listener": "*",
    "@typeberry/logger": "*",
    "@typeberry/workers-api": "*"
  },
  "devDependencies": {
    "@typeberry/config": "*",
    "@typeberry/workers-api-node": "*"
  },
  "scripts": {
    "test": "tsx --test $(find . -type f -name '*.test.ts' | tr '\\n' ' ')"
  },
  "author": "Fluffy Labs",
  "license": "MPL-2.0",
  "type": "module"
}
```
