---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/block-json/work-report.ts#L1-L92
title: packages/jam/block-json/work-report.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 0
chunk_total: 1
content_sha: b7f336e8b80c0eb1fe9aab34ce89a7855e1b50b1d151e231c5555a5c7ece3214
language: typescript
---
`packages/jam/block-json/work-report.ts` (lines 1–92)

```typescript
import { type CoreIndex, type ServiceGas, tryAsServiceGas } from "@typeberry/block";
import { type AuthorizerHash, type RefineContext, WorkPackageInfo } from "@typeberry/block/refine-context.js";
import { tryAsWorkItemsCount } from "@typeberry/block/work-package.js";
import { WorkPackageSpec, WorkReport } from "@typeberry/block/work-report.js";
import type { WorkResult } from "@typeberry/block/work-result.js";
import { BytesBlob } from "@typeberry/bytes";
import { FixedSizeArray } from "@typeberry/collections";
import { json } from "@typeberry/json-parser";
import { tryAsU16, type U16 } from "@typeberry/numbers";
import { fromJson } from "./common.js";
import type { JsonObject } from "./json-format.js";
import { refineContextFromJson } from "./refine-context.js";
import { workResultFromJson } from "./work-result.js";

type JsonWorkPackageSpec = Omit<JsonObject<WorkPackageSpec>, "erasure_shards"> & {
  erasure_shards?: U16;
};

const workPackageSpecFromJson = json.object<JsonWorkPackageSpec, WorkPackageSpec>(
  {
    hash: fromJson.bytes32(),
    length: "number",
    erasure_root: fromJson.bytes32(),
    erasure_shards: json.optional("number"),
    exports_root: fromJson.bytes32(),
    exports_count: "number",
  },
  ({ hash, length, erasure_root, erasure_shards, exports_root, exports_count }) =>
    WorkPackageSpec.create({
      hash,
      length,
      erasureRoot: erasure_root,
      erasureShards: erasure_shards ?? tryAsU16(0),
      exportsRoot: exports_root,
      exportsCount: exports_count,
    }),
);

export const segmentRootLookupItemFromJson = json.object<JsonObject<WorkPackageInfo>, WorkPackageInfo>(
  {
    work_package_hash: fromJson.bytes32(),
    segment_tree_root: fromJson.bytes32(),
  },
  ({ work_package_hash, segment_tree_root }) =>
    WorkPackageInfo.create({ workPackageHash: work_package_hash, segmentTreeRoot: segment_tree_root }),
);

export const workReportFromJson = json.object<JsonWorkReport, WorkReport>(
  {
    package_spec: workPackageSpecFromJson,
    context: refineContextFromJson,
    core_index: "number",
    authorizer_hash: fromJson.bytes32(),
    auth_output: json.fromString(BytesBlob.parseBlob),
    segment_root_lookup: json.array(segmentRootLookupItemFromJson),
    results: json.array(workResultFromJson),
    auth_gas_used: json.fromBigInt((x) => tryAsServiceGas(x)),
  },
  ({
    package_spec,
    context,
    core_index,
    authorizer_hash,
    auth_output,
    results,
    segment_root_lookup,
    auth_gas_used,
  }) => {
    const fixedSizeResults = FixedSizeArray.new(results, tryAsWorkItemsCount(results.length));
    return WorkReport.create({
      workPackageSpec: package_spec,
      context,
      coreIndex: core_index,
      authorizerHash: authorizer_hash,
      authorizationOutput: auth_output,
      segmentRootLookup: segment_root_lookup,
      results: fixedSizeResults,
      authorizationGasUsed: auth_gas_used,
    });
  },
);

type JsonWorkReport = {
  package_spec: WorkPackageSpec;
  context: RefineContext;
  core_index: CoreIndex;
  authorizer_hash: AuthorizerHash;
  auth_output: BytesBlob;
  segment_root_lookup: WorkPackageInfo[];
  results: WorkResult[];
  auth_gas_used: ServiceGas;
};
```
