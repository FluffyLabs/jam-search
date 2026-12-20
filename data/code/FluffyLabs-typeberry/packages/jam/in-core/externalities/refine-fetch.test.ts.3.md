---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/in-core/externalities/refine-fetch.test.ts#L253-L274
title: packages/jam/in-core/externalities/refine-fetch.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 3
chunk_total: 4
content_sha: 4f6a85ca0aa7a0e19e2141c6a5403cc897e8e37d25c859d21d29a4664e7660df
language: typescript
---
`packages/jam/in-core/externalities/refine-fetch.test.ts` (lines 253–274)

```typescript
    assert.strictEqual(payload.length, 5);
    assert.ok(payload.raw.every((x: number) => x === 0xab));
  });

  it("should return null for payload when index is out of range", () => {
    const ext = prepareRefineData();
    assert.strictEqual(ext.workItemPayload(tryAsU64(99)), null);
  });

  // guard against silent accidental changes to the helpers — tryAsU32 ensures
  // encoded lengths match GP's S(w) spec.
  it("uses unsigned little-endian u32 for payload length regardless of platform", () => {
    const items = [buildWorkItem({ service: 1, payloadLen: 0x1234 })];
    const ext = prepareRefineData({ items });
    const one = ext.oneWorkItem(tryAsU64(0));
    assert.ok(one !== null);
    const payloadLen = new DataView(one.raw.buffer, one.raw.byteOffset + 58, 4).getUint32(0, true);
    assert.strictEqual(payloadLen, 0x1234);
    // tryAsU32 would throw on negative values
    assert.doesNotThrow(() => tryAsU32(0x1234));
  });
});
```
