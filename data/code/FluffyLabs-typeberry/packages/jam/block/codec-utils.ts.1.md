---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/block/codec-utils.ts#L115-L144
title: packages/jam/block/codec-utils.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 1
chunk_total: 2
content_sha: 20c4f51475a700a72561b26ac6c5f2de3bb661790d611922f59aed711b94ad11
language: typescript
---
`packages/jam/block/codec-utils.ts` (lines 115–144)

```typescript
      e.varU32(tryAsU32(data.length));

      for (const v of data) {
        value.encode(e, v);
      }
    },
    (d) => {
      const map = HashDictionary.new<K, T>();
      const len = d.varU32();
      let prevValue = null as null | T;
      for (let i = 0; i < len; i += 1) {
        const v = value.decode(d);
        const k = extractKey(v);
        if (map.has(k)) {
          throw new Error(`Duplicate item in the dictionary encoding: "${k}"!`);
        }
        if (prevValue !== null && compare(prevValue, v).isGreaterOrEqual()) {
          throw new Error(`The keys in dictionary encoding are not sorted "${prevValue}" >= "${v}"!`);
        }
        map.set(k, v);
        prevValue = v;
      }
      return map;
    },
    (s) => {
      const len = s.decoder.varU32();
      s.sequenceFixLen(value, len);
    },
  );
};
```
