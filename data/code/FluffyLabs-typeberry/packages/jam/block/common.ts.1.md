---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/block/common.ts#L91-L98
title: packages/jam/block/common.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 1
chunk_total: 2
content_sha: d4109b9b668e0c0a43635d92bd193ca8d0ae1dd1c5e89e083a12636bb041379d
language: typescript
---
`packages/jam/block/common.ts` (lines 91–98)

```typescript
    Invalid per-epoch-block array length. Expected ${spec.epochLength}, got: ${array.length}
  `;
  return asKnownSize(array);
}
export const codecPerEpochBlock = <T, V>(val: Descriptor<T, V>): Descriptor<PerEpochBlock<T>, SequenceView<T, V>> =>
  codecWithContext((context) => {
    return codecKnownSizeArray(val, { fixedLength: context.epochLength });
  });
```
