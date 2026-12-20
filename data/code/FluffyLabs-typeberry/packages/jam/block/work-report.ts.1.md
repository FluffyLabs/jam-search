---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/block/work-report.ts#L108-L129
title: packages/jam/block/work-report.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 1
chunk_total: 2
content_sha: c1738c9a826bd94c7fd1c01afcf10dde8643417119f62c2750393664f1fd2175
language: typescript
---
`packages/jam/block/work-report.ts` (lines 108–129)

```typescript
    public readonly workPackageSpec: WorkPackageSpec,
    /** `c`: Refinement context. */
    public readonly context: RefineContext,
    /** *`c`*: Core index on which the work is done. */
    public readonly coreIndex: CoreIndex,
    /** *`a`*: Hash of the authorizer. */
    public readonly authorizerHash: AuthorizerHash,
    /** `o`: Authorization output. */
    public readonly authorizationOutput: BytesBlob,
    /** `l`: Segment-root lookup
     * In GP segment-root lookup is a dictionary but dictionary and var-len sequence are equal from codec perspective
     * https://graypaper.fluffylabs.dev/#/579bd12/13ab0013ad00
     */
    public readonly segmentRootLookup: readonly WorkPackageInfo[],
    /** `r`: The results of evaluation of each of the items in the work package. */
    public readonly results: FixedSizeArray<WorkResult, WorkItemsCount>,
    /** *`g`*: Gas used during authorization. */
    public readonly authorizationGasUsed: ServiceGas,
  ) {
    super();
  }
}
```
