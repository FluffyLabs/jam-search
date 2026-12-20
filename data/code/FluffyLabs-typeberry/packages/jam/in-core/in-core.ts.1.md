---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/in-core/in-core.ts#L93-L215
title: packages/jam/in-core/in-core.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 1
chunk_total: 3
content_sha: a2f10c1ae1ddfe8eec728505ebd5b9d2627ffacac18bf16f5184d6747011d65a
language: typescript
---
`packages/jam/in-core/in-core.ts` (lines 93–215)

```typescript
        RefineError.StateRootMismatch,
        () =>
          `State at ${context.anchor} does not match expected root hash. Ours: ${stateRoot}, expected: ${context.stateRoot}`,
      );
    }

    // TODO [ToDr] GP link
    // Verify lookup anchor state
    const lookupState = this.states.getState(context.lookupAnchor);
    if (lookupState === null) {
      return Result.error(RefineError.StateMissing, () => `Lookup state at block ${context.lookupAnchor} is missing.`);
    }

    // TODO [ToDr] GP link
    if (lookupState.timeslot !== context.lookupAnchorSlot) {
      return Result.error(
        RefineError.InvalidLookupAnchorSlot,
        () =>
          `Lookup anchor slot does not match the one is state. Ours: ${lookupState.timeslot}, expected: ${context.lookupAnchorSlot}`,
      );
    }

    // Eagerly build the per-package fetch data so we pay the encoding cost
    const packageFetchData = buildWorkPackageFetchData(this.chainSpec, workPackageAndHash.data);

    // Check authorization
    const authResult = await this.isAuthorized.invoke(state, core, packageFetchData);
    if (authResult.isError) {
      return Result.error(
        RefineError.AuthorizationError,
        () => `Authorization error: ${AuthorizationError[authResult.error]}: ${authResult.details()}.`,
      );
    }

    logger.log`[core:${core}] Authorized. Proceeding with work items verification. Anchor=${context.anchor}`;

    // Verify the work items
    let exportOffset = 0;
    const refineResults: RefineItemResult[] = [];
    for (const [idx, item] of items.entries()) {
      logger.info`[core:${core}][i:${idx}] Refining item for service ${item.service}.`;

      const result = await this.refineItem.invoke(
        state,
        lookupState,
        packageFetchData,
        idx,
        item,
        imports,
        extrinsics,
        core,
        workPackageHash,
        exportOffset,
        authResult.ok.authorizationOutput,
      );
      refineResults.push(result);
      exportOffset += result.exports.length;
    }

    // amalgamate the work report now
    return Result.ok(
      InCore.amalgamateWorkReport(
        asKnownSize(refineResults),
        authResult.ok,
        workPackageHash,
        context,
        core,
        this.blake2b,
      ),
    );
  }

  private static amalgamateWorkReport(
    refineResults: PerWorkItem<RefineItemResult>,
    authResult: AuthorizationOk,
    workPackageHash: WorkPackageHash,
    context: RefineContext,
    coreIndex: CoreIndex,
    blake2b: Blake2b,
  ) {
    // unzip exports and work results for each work item
    const exports = refineResults.map((x) => x.exports);
    const results = refineResults.map((x) => x.result);

    const { authorizerHash, authorizationGasUsed, authorizationOutput, ...authRest } = authResult;
    assertEmpty(authRest);

    // TODO [ToDr] Compute erasure root
    const erasureRoot = Bytes.zero(HASH_SIZE);
    const exportsRoot = computeExportsRoot(exports, blake2b);
    const exportsCount = exports.reduce((acc, x) => acc + x.length, 0);

    // TODO [ToDr] Segment root lookup computation?
    const segmentRootLookup = [
      WorkPackageInfo.create({
        workPackageHash,
        segmentTreeRoot: exportsRoot,
      }),
    ];

    // TODO [ToDr] Auditable work bundle length?
    const workBundleLength = tryAsU32(0);

    // TODO [MaSi]: Number of erasure shards (GP 0.8.0)?
    const erasureShards = tryAsU16(0);

    return {
      report: WorkReport.create({
        workPackageSpec: WorkPackageSpec.create({
          length: workBundleLength,
          hash: workPackageHash,
          erasureRoot,
          erasureShards,
          exportsRoot,
          // safe to convert, since we have limit on number of
          // exports per item and a limit for number of items
          exportsCount: tryAsU16(exportsCount),
        }),
        context,
        coreIndex,
        authorizerHash,
        authorizationGasUsed,
        authorizationOutput,
```
