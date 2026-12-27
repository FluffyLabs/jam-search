---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/workers/jam-network/messages.ts#L1-L28
title: packages/workers/jam-network/messages.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 361d57b4b8bd38b638447befb76c92eeed939c7b6119625e025fbc5936d60276
language: typescript
---
`packages/workers/jam-network/messages.ts` (lines 1–28)

```typescript
import { Block } from "@typeberry/block/block.js";
import { headerViewWithHashCodec } from "@typeberry/block/header.js";
import { codec } from "@typeberry/codec";
import { createProtocol } from "@typeberry/workers-api/protocol.js";
import type { Api, Internal } from "@typeberry/workers-api/types.js";

/** Browser-safe protocol shared by real and manually controlled networking workers. */
export const protocol = createProtocol("net", {
  toWorker: {
    newHeader: {
      request: headerViewWithHashCodec,
      response: codec.nothing,
    },
    finish: {
      request: codec.nothing,
      response: codec.nothing,
    },
  },
  fromWorker: {
    blocks: {
      request: codec.sequenceVarLen(Block.Codec.View),
      response: codec.nothing,
    },
  },
});

export type NetworkingInternal = Internal<typeof protocol>;
export type NetworkingApi = Api<typeof protocol>;
```
