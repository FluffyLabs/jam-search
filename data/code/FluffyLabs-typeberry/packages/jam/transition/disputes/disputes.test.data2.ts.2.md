---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/transition/disputes/disputes.test.data2.ts#L189-L221
title: packages/jam/transition/disputes/disputes.test.data2.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 2
chunk_total: 3
content_sha: 6abb6e284203aeab8c17f05b83886a4d892aa439aff8cf6308bd08c2104a9f82
language: typescript
---
`packages/jam/transition/disputes/disputes.test.data2.ts` (lines 189–221)

```typescript
    lookupAnchorSlot: tryAsTimeSlot(0),
    lookupAnchorStateRoot: Bytes.zero(HASH_SIZE).asOpaque(),
    prerequisites: [],
  });
  return WorkReport.create({
    workPackageSpec,
    context,
    coreIndex: tryAsCoreIndex(coreIndex),
    authorizerHash: Bytes.zero(HASH_SIZE).asOpaque(),
    authorizationOutput: BytesBlob.parseBlob("0x030201"),
    segmentRootLookup: [],
    results: FixedSizeArray.new(
      [
        WorkResult.create({
          serviceId: tryAsServiceId(coreIndex),
          codeHash: Bytes.zero(HASH_SIZE).asOpaque(),
          payloadHash: Bytes.zero(HASH_SIZE).asOpaque(),
          gas: tryAsServiceGas(42),
          result: WorkExecResult.ok(BytesBlob.parseBlob("0x010203")),
          load: WorkRefineLoad.create({
            gasUsed: tryAsServiceGas(0),
            importedSegments: tryAsU32(0),
            exportedSegments: tryAsU32(0),
            extrinsicSize: tryAsU32(0),
            extrinsicCount: tryAsU32(0),
          }),
        }),
      ],
      tryAsU8(1),
    ),
    authorizationGasUsed: tryAsServiceGas(0),
  });
}
```
