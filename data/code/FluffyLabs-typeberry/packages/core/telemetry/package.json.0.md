---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/telemetry/package.json#L1-L19
title: packages/core/telemetry/package.json
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 9b8de6e368c92f23b8f4f7006a20e0a33378289cd5618fa98c3fee75e762296c
language: json
---
`packages/core/telemetry/package.json` (lines 1–19)

```json
{
  "name": "@typeberry/telemetry",
  "version": "0.11.0",
  "description": "OpenTelemetry initialization utilities for Typeberry",
  "license": "MPL-2.0",
  "author": "Fluffy Labs",
  "main": "index.ts",
  "type": "module",
  "dependencies": {
    "@opentelemetry/auto-instrumentations-node": "^0.84.1",
    "@opentelemetry/exporter-metrics-otlp-http": "^0.302.0",
    "@opentelemetry/resources": "^3.1.2",
    "@opentelemetry/sdk-metrics": "^3.1.2",
    "@opentelemetry/sdk-node": "^0.302.0",
    "@opentelemetry/semantic-conventions": "^1.45.0",
    "@typeberry/logger": "*",
    "@typeberry/utils": "*"
  }
}
```
