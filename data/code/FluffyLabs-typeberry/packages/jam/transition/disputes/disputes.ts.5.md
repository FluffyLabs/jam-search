---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/transition/disputes/disputes.ts#L470-L481
title: packages/jam/transition/disputes/disputes.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 5
chunk_total: 6
content_sha: 9812424a9211c81d6b81cdae47c3efe78c2a7cc9da469adc93c3a2fb3f3ad9e0
language: typescript
---
`packages/jam/transition/disputes/disputes.ts` (lines 470–481)

```typescript
    const disputesRecords = this.getUpdatedDisputesRecords(newItems, offendersMark);
    const availabilityAssignment = this.getClearedCoreAssignment(v);

    return Result.ok({
      offendersMark,
      stateUpdate: {
        disputesRecords,
        availabilityAssignment,
      },
    });
  }
}
```
