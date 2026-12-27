---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/workers/comms-authorship-network/tickets-message.ts#L1-L22
title: packages/workers/comms-authorship-network/tickets-message.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: ed86959c28b25b5e767771b4f77156eb63e0485907963e4a477e1eef6a702ea4
language: typescript
---
`packages/workers/comms-authorship-network/tickets-message.ts` (lines 1–22)

```typescript
import type { Epoch } from "@typeberry/block";
import { SignedTicket } from "@typeberry/block/tickets.js";
import { type CodecRecord, codec } from "@typeberry/codec";
import { WithDebug } from "@typeberry/utils/debug.js";

export class TicketsMessage extends WithDebug {
  static Codec = codec.Class(TicketsMessage, {
    epochIndex: codec.u32.asOpaque<Epoch>(),
    tickets: codec.sequenceVarLen(SignedTicket.Codec),
  });

  static create({ epochIndex, tickets }: CodecRecord<TicketsMessage>) {
    return new TicketsMessage(epochIndex, tickets);
  }

  private constructor(
    public readonly epochIndex: Epoch,
    public readonly tickets: SignedTicket[],
  ) {
    super();
  }
}
```
