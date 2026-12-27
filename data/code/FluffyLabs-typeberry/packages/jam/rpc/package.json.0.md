---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/rpc/package.json#L1-L40
title: packages/jam/rpc/package.json
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 3decc8ad52270b652bcd148083d866fd5333ed04daeecd2a525fbdd4871ac908
language: json
---
`packages/jam/rpc/package.json` (lines 1–40)

```json
{
  "name": "@typeberry/rpc",
  "version": "0.11.0",
  "description": "A JSON RPC server for Typeberry.",
  "license": "MPL-2.0",
  "author": "Fluffy Labs",
  "type": "module",
  "main": "index.ts",
  "scripts": {
    "test": "tsx --test $(find . -type f -name '*.test.ts' | tr '\\n' ' ')",
    "test:e2e": "npm run test:e2e-setup && npm run test:e2e-run",
    "test:e2e-setup": "NODE_ENV=development GP_VERSION=0.7.2 tsx ./test/e2e-setup.ts",
    "test:e2e-run": "NODE_ENV=development GP_VERSION=0.7.2 tsx --test ./test/e2e.ts"
  },
  "dependencies": {
    "@typeberry/block": "*",
    "@typeberry/bytes": "*",
    "@typeberry/codec": "*",
    "@typeberry/collections": "*",
    "@typeberry/config": "*",
    "@typeberry/database": "*",
    "@typeberry/hash": "*",
    "@typeberry/in-core": "*",
    "@typeberry/logger": "*",
    "@typeberry/numbers": "*",
    "@typeberry/rpc-validation": "*",
    "@typeberry/state": "*",
    "@typeberry/transition": "*",
    "@typeberry/utils": "*",
    "ws": "^8.23.2",
    "zod": "^4.6.7"
  },
  "devDependencies": {
    "@typeberry/config-node": "*",
    "@typeberry/node": "*",
    "@typeberry/rpc-client": "*",
    "@typeberry/workers-api-node": "*",
    "@types/ws": "^8.18.2"
  }
}
```
