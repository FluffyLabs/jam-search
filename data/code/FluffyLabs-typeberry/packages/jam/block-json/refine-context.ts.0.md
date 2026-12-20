---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/block-json/refine-context.ts#L1-L50
title: packages/jam/block-json/refine-context.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-16T23:30:22Z'
last_modified: '2026-12-16T23:30:22Z'
chunk_index: 0
chunk_total: 1
content_sha: 97872957f857b84b7a2fa1cc514408cb37ddcd0503968b1d8198f1acfde3cd08
language: typescript
---
`packages/jam/block-json/refine-context.ts` (lines 1–50)

```typescript
import { type HeaderHash, type StateRootHash, type TimeSlot, tryAsTimeSlot } from "@typeberry/block";
import { type BeefyHash, RefineContext, type WorkPackageHash } from "@typeberry/block/refine-context.js";
import { Bytes } from "@typeberry/bytes";
import { HASH_SIZE } from "@typeberry/hash";
import { json } from "@typeberry/json-parser";
import { fromJson } from "./common.js";

export const refineContextFromJson = json.object<JsonRefineContext, RefineContext>(
  {
    anchor: fromJson.bytes32(),
    anchor_slot: json.optional("number"),
    state_root: fromJson.bytes32(),
    beefy_root: fromJson.bytes32(),
    lookup_anchor: fromJson.bytes32(),
    lookup_anchor_slot: "number",
    lookup_anchor_state_root: json.optional(fromJson.bytes32()),
    prerequisites: json.array(fromJson.bytes32()),
  },
  ({
    anchor,
    anchor_slot,
    state_root,
    beefy_root,
    lookup_anchor,
    lookup_anchor_slot,
    lookup_anchor_state_root,
    prerequisites,
  }) =>
    RefineContext.create({
      anchor,
      anchorSlot: anchor_slot ?? tryAsTimeSlot(0),
      stateRoot: state_root,
      beefyRoot: beefy_root,
      lookupAnchor: lookup_anchor,
      lookupAnchorSlot: lookup_anchor_slot,
      lookupAnchorStateRoot: lookup_anchor_state_root ?? Bytes.zero(HASH_SIZE).asOpaque(),
      prerequisites,
    }),
);

type JsonRefineContext = {
  anchor: HeaderHash;
  anchor_slot?: TimeSlot;
  state_root: StateRootHash;
  beefy_root: BeefyHash;
  lookup_anchor: HeaderHash;
  lookup_anchor_slot: TimeSlot;
  lookup_anchor_state_root?: StateRootHash;
  prerequisites: WorkPackageHash[];
};
```
