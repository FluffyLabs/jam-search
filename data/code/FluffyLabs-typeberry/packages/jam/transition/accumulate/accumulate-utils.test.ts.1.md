---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/transition/accumulate/accumulate-utils.test.ts#L95-L106
title: packages/jam/transition/accumulate/accumulate-utils.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 1
chunk_total: 2
content_sha: 71a5aecf6a5f75e598350b9da05213544eab8540bc845d07a34feab4d839e040
language: typescript
---
`packages/jam/transition/accumulate/accumulate-utils.test.ts` (lines 95–106)

```typescript
    it("should generate next service id correctly", () => {
      const serviceId = tryAsServiceId(5);
      const entropy: EntropyHash = Bytes.fill(HASH_SIZE, 4).asOpaque();
      const timeslot = tryAsTimeSlot(6);
      const expectedServiceId = tryAsServiceId(2596254713);

      const result = generateNextServiceId({ serviceId, entropy, timeslot }, tinyChainSpec, blake2b);

      assert.strictEqual(result, expectedServiceId);
    });
  });
});
```
