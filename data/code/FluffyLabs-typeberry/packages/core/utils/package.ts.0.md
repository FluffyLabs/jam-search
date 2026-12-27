---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/utils/package.ts#L1-L5
title: packages/core/utils/package.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 58cdfb8878404955c1f2eaee6b5ee5568e07fc1690ff80788ea174423a7fa87a
language: typescript
---
`packages/core/utils/package.ts` (lines 1–5)

```typescript
// eslint-disable-next-line import-x/no-relative-packages
import pkg from "../../../package.json" with { type: "json" };

export const name = pkg.name;
export const version = pkg.version;
```
