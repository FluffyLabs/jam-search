---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/bin/test-runner/package.json#L1-L51
title: bin/test-runner/package.json
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 0
chunk_total: 1
content_sha: c53a02bdacaef04fd163ca8b8b2c0f4640159c3651d331cb81b53c93c3d5a375
language: json
---
`bin/test-runner/package.json` (lines 1–51)

```json
{
  "name": "@typeberry/test-runner",
  "version": "0.11.0",
  "description": "JAM-test-vectors runner.",
  "main": "index.ts",
  "dependencies": {
    "@typeberry/block": "*",
    "@typeberry/block-json": "*",
    "@typeberry/bytes": "*",
    "@typeberry/codec": "*",
    "@typeberry/collections": "*",
    "@typeberry/config": "*",
    "@typeberry/config-node": "*",
    "@typeberry/crypto": "*",
    "@typeberry/database": "*",
    "@typeberry/disputes": "*",
    "@typeberry/erasure-coding": "*",
    "@typeberry/hash": "*",
    "@typeberry/json-parser": "*",
    "@typeberry/logger": "*",
    "@typeberry/numbers": "*",
    "@typeberry/pvm-interface": "*",
    "@typeberry/pvm-interpreter": "*",
    "@typeberry/safrole": "*",
    "@typeberry/shuffling": "*",
    "@typeberry/state": "*",
    "@typeberry/state-json": "*",
    "@typeberry/state-merkleization": "*",
    "@typeberry/state-vectors": "*",
    "@typeberry/transition": "*",
    "@typeberry/trie": "*",
    "@typeberry/utils": "*",
    "json-bigint-patch": "0.0.8",
    "minimist": "^1.2.8"
  },
  "scripts": {
    "start": "tsx --test-timeout=900000 ./index.ts",
    "w3f:0.7.2": "GP_VERSION=0.7.2 tsx ./w3f-072.ts",
    "w3f-davxy:0.7.1": "GP_VERSION=0.7.1 tsx ./w3f-davxy-071.ts",
    "w3f-davxy:0.7.2": "GP_VERSION=0.7.2 tsx ./w3f-davxy-072.ts",
    "jam-conformance-test-vectors:0.8.0": "GP_VERSION=0.8.0 tsx ./jam-conformance-test-vectors-080.ts",
    "jam-conformance:0.7.1": "GP_VERSION=0.7.1 tsx ./jam-conformance-071.ts",
    "jam-conformance:0.7.2": "GP_VERSION=0.7.2 tsx ./jam-conformance-072.ts",
    "javajam:0.7.1": "GP_VERSION=0.7.1 tsx ./javajam-071.ts",
    "local:0.7.2": "GP_VERSION=0.7.2 tsx ./local.ts",
    "test": "tsx --test $(find . -type f -name '*.test.ts' | tr '\\n' ' ')"
  },
  "author": "Fluffy Labs",
  "license": "MPL-2.0",
  "type": "module"
}
```
