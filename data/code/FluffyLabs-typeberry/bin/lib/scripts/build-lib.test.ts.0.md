---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/bin/lib/scripts/build-lib.test.ts#L1-L38
title: bin/lib/scripts/build-lib.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 1ab23a614ccd93be2c7ff84d03f25264a3790d61b2d602b0a39a524331488ec9
language: typescript
---
`bin/lib/scripts/build-lib.test.ts` (lines 1–38)

```typescript
import assert from "node:assert";
import { describe, it } from "node:test";
import { rewriteImportsContent } from "./build-lib.js";

describe("build-lib import rewriting", () => {
  const packageMap = {
    "@typeberry/bytes": "packages/core/bytes",
    "@typeberry/workers-api": "packages/workers/api",
  };

  it("rewrites static import/export statements and inline import() type queries", () => {
    const input = [
      'import { Bytes } from "@typeberry/bytes";',
      'export * from "@typeberry/workers-api/types.js";',
      'export declare const protocol: import("@typeberry/workers-api/types.js").LousyProtocol<{',
      '  x: import("@typeberry/bytes").Bytes<32>;',
      '  y: import("./local.js").Local;',
      '  z: import("eventemitter3").EventEmitter;',
      "}>;",
    ].join("\n");

    const { content, modified } = rewriteImportsContent(input, packageMap);

    assert.strictEqual(modified, true);
    assert.strictEqual(
      content,
      [
        'import { Bytes } from "#@typeberry/bytes";',
        'export * from "#@typeberry/workers-api/types.js";',
        'export declare const protocol: import("#@typeberry/workers-api/types.js").LousyProtocol<{',
        '  x: import("#@typeberry/bytes").Bytes<32>;',
        '  y: import("./local.js").Local;',
        '  z: import("eventemitter3").EventEmitter;',
        "}>;",
      ].join("\n"),
    );
  });
});
```
