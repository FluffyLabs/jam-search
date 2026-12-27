---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/networking-offline/index.test.ts#L1-L90
title: packages/jam/networking-offline/index.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 5
content_sha: 713bb59799ffc73b5d12bea6c6096018e8afbd6b49d0ff112fb774769454060c
language: typescript
---
`packages/jam/networking-offline/index.test.ts` (lines 1–90)

```typescript
import assert from "node:assert";
import fs from "node:fs";
import { builtinModules } from "node:module";
import path from "node:path";
import { describe, it } from "node:test";
import { fileURLToPath } from "node:url";
import { Block, emptyBlock, type HeaderHash, reencodeAsView, tryAsEpoch } from "@typeberry/block";
import { SignedTicket, tryAsTicketAttempt } from "@typeberry/block/tickets.js";
import { Bytes } from "@typeberry/bytes";
import { tinyChainSpec } from "@typeberry/config";
import { HASH_SIZE, WithHash } from "@typeberry/hash";
import { protocol as networkingProtocol } from "@typeberry/jam-network/messages.js";
import { Channel, DirectPort, startSameThread } from "@typeberry/workers-api";
import { ThreadPort } from "@typeberry/workers-api-node/port.js";
import {
  authorshipProtocol,
  createAuthorshipNetworkingComms,
  OfflineNetworking,
  startOfflineNetworkingWorker,
  TicketsMessage,
} from "./index.js";

const BANDERSNATCH_PROOF_BYTES = 784;

function makeSignedTicket(attempt: number, fillByte: number): SignedTicket {
  return SignedTicket.create({
    attempt: tryAsTicketAttempt(attempt),
    signature: Bytes.fill(BANDERSNATCH_PROOF_BYTES, fillByte).asOpaque<SignedTicket["signature"]>(),
  });
}

describe("OfflineNetworking", () => {
  it("routes all inbound and outbound networking messages", async () => {
    const [networkingPort, authorshipPort] = DirectPort.pair();
    const worker = startOfflineNetworkingWorker(networkingPort);
    const authorship = createAuthorshipNetworkingComms(authorshipPort);

    const block = reencodeAsView(Block.Codec, emptyBlock(), tinyChainSpec);
    const receivedBatches: (typeof block)[][] = [];
    worker.network.setOnBlocks(async (blocks) => {
      receivedBatches.push(blocks);
    });
    await worker.offline.submitBlock(block);
    await worker.offline.submitBlocks([]);
    await worker.offline.submitBlocks([block, block]);
    assert.deepStrictEqual(receivedBatches, [[block], [], [block, block]]);

    const header = WithHash.new(Bytes.zero(HASH_SIZE).asOpaque<HeaderHash>(), block.header.view());
    let announcedHeader: typeof header | null = null;
    worker.offline.announcedHeaders.once((value) => {
      announcedHeader = value;
    });
    await worker.network.sendNewHeader(header);
    assert.strictEqual(announcedHeader, header);

    const tickets = TicketsMessage.create({ epochIndex: tryAsEpoch(1), tickets: [] });
    let announcedTickets: TicketsMessage | null = null;
    worker.offline.announcedTickets.once((value) => {
      announcedTickets = value;
    });
    await authorship.sendTickets(tickets);
    assert.strictEqual(announcedTickets, tickets);

    let replacement: TicketsMessage | null = null;
    worker.offline.ticketPoolReplacements.once((value) => {
      replacement = value;
    });
    await authorship.sendReplaceTicketPool(tickets);
    assert.strictEqual(replacement, tickets);
    assert.strictEqual(worker.offline.lastTicketPoolReplacement, tickets);

    const receivedTickets: TicketsMessage[] = [];
    let acceptTickets = true;
    authorship.setOnReceivedTickets(async (value) => {
      receivedTickets.push(value);
      return acceptTickets;
    });
    assert.strictEqual(await worker.offline.submitTickets(tickets.epochIndex, tickets.tickets), true);
    acceptTickets = false;
    assert.strictEqual(await worker.offline.submitTickets(tickets.epochIndex, tickets.tickets), false);
    assert.strictEqual(receivedTickets[0].epochIndex, tickets.epochIndex);
    assert.deepStrictEqual(receivedTickets[0].tickets, tickets.tickets);
    assert.strictEqual(receivedTickets.length, 2);

    const doneEvents: string[] = [];
    worker.offline.announcedHeaders.onceDone(() => doneEvents.push("headers"));
    worker.offline.announcedTickets.onceDone(() => doneEvents.push("tickets"));
    worker.offline.ticketPoolReplacements.onceDone(() => doneEvents.push("replacements"));

    const firstFinish = worker.finish();
```
