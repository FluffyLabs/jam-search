---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/rpc-client/package.json#L1-L21
title: packages/jam/rpc-client/package.json
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 9483cb89d5d1ca230fbd9b7701c060a93fb642af7d814ec2a5f8976358143409
language: json
---
`packages/jam/rpc-client/package.json` (lines 1–21)

```json
{
  "name": "@typeberry/rpc-client",
  "version": "0.11.0",
  "description": "A TypeScript JAM JSON-RPC client.",
  "main": "index.ts",
  "dependencies": {
    "@opentelemetry/auto-instrumentations-node": "^0.84.1",
    "@opentelemetry/exporter-metrics-otlp-http": "^0.302.0",
    "@opentelemetry/sdk-node": "^0.302.0",
    "@typeberry/logger": "*",
    "@typeberry/rpc-validation": "*",
    "eventemitter3": "^5.0.4",
    "ws": "^8.23.2"
  },
  "scripts": {
    "test": "tsx --test $(find . -type f -name '*.test.ts' | tr '\\n' ' ')"
  },
  "author": "Fluffy Labs",
  "license": "MPL-2.0",
  "type": "module"
}
```
