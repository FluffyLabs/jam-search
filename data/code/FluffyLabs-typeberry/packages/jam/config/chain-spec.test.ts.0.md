---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/config/chain-spec.test.ts#L1-L18
title: packages/jam/config/chain-spec.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 0
chunk_total: 1
content_sha: 39b99f8a173bc7fe81fd5f36a0efec0d5a29edf9da7004c768d9cb683e3fbe77
language: typescript
---
`packages/jam/config/chain-spec.test.ts` (lines 1–18)

```typescript
import assert from "node:assert";
import { describe, it } from "node:test";
import { tryAsU16 } from "@typeberry/numbers";
import { ChainSpec, fullChainSpec, tinyChainSpec } from "./chain-spec.js";

describe("ChainSpec", () => {
  it("should compute validators super majority", () => {
    assert.strictEqual(tinyChainSpec.validatorsSuperMajority, 5);
    assert.strictEqual(fullChainSpec.validatorsSuperMajority, 683);
  });

  it("should compute validators super majority when validators count is not divisible by 3", () => {
    const spec = ChainSpec.new({ ...tinyChainSpec, validatorsCount: tryAsU16(8) });

    assert.strictEqual(spec.validatorsSuperMajority, 6);
    assert.strictEqual(spec.thirdOfValidators, 2);
  });
});
```
