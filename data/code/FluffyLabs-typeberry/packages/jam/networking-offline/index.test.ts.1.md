---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/networking-offline/index.test.ts#L87-L183
title: packages/jam/networking-offline/index.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 1
chunk_total: 5
content_sha: d0a0d33a7e39f89a5459c9a03438d794c900c46278add9773c0d4920130a444a
language: typescript
---
`packages/jam/networking-offline/index.test.ts` (lines 87–183)

```typescript
    worker.offline.announcedTickets.onceDone(() => doneEvents.push("tickets"));
    worker.offline.ticketPoolReplacements.onceDone(() => doneEvents.push("replacements"));

    const firstFinish = worker.finish();
    assert.strictEqual(worker.finish(), firstFinish);
    await firstFinish;
    assert.deepStrictEqual(doneEvents, ["headers", "tickets", "replacements"]);
    await assert.rejects(worker.offline.submitBlock(block), /Offline networking has finished/);
    await assert.rejects(
      worker.offline.submitTickets(tickets.epochIndex, tickets.tickets),
      /Offline networking has finished/,
    );
  });

  it("defaults to rejecting tickets when authorshipPort is omitted", async () => {
    const worker = startOfflineNetworkingWorker();
    const accepted = await worker.offline.submitTickets(tryAsEpoch(0), [makeSignedTicket(0, 1)]);
    assert.strictEqual(accepted, false);
    await worker.finish();
  });

  it("isolates submitted ticket batches and signature bytes from caller mutations", async () => {
    const [networkingPort, authorshipPort] = DirectPort.pair();
    const worker = startOfflineNetworkingWorker(networkingPort);
    const authorship = createAuthorshipNetworkingComms(authorshipPort);

    let releaseHandler!: () => void;
    const handlerPaused = new Promise<void>((resolve) => {
      releaseHandler = resolve;
    });
    let observedBeforeAwait: { attempt: number; firstByte: number }[] = [];
    let observedAfterAwait: { attempt: number; firstByte: number }[] = [];

    authorship.setOnReceivedTickets(async ({ tickets }) => {
      observedBeforeAwait = tickets.map((t) => ({ attempt: t.attempt, firstByte: t.signature.raw[0] }));
      await handlerPaused;
      observedAfterAwait = tickets.map((t) => ({ attempt: t.attempt, firstByte: t.signature.raw[0] }));
      return true;
    });

    const ticket0 = makeSignedTicket(0, 0xaa);
    const ticket1 = makeSignedTicket(1, 0xbb);
    const callerBatch = [ticket0, ticket1];

    const submitted = worker.offline.submitTickets(tryAsEpoch(2), callerBatch);
    callerBatch.reverse();
    ticket0.signature.raw.fill(0x00);
    ticket1.signature.raw.fill(0xff);
    releaseHandler();

    assert.strictEqual(await submitted, true);
    assert.deepStrictEqual(observedBeforeAwait, [
      { attempt: 0, firstByte: 0xaa },
      { attempt: 1, firstByte: 0xbb },
    ]);
    assert.deepStrictEqual(observedAfterAwait, [
      { attempt: 0, firstByte: 0xaa },
      { attempt: 1, firstByte: 0xbb },
    ]);

    await worker.finish();
    authorship.destroy();
  });

  it("completes protocol acks and cleanup even when observers throw", async () => {
    const [networkingPort, authorshipPort] = DirectPort.pair();
    const worker = startOfflineNetworkingWorker(networkingPort);
    const authorship = createAuthorshipNetworkingComms(authorshipPort);

    const block = reencodeAsView(Block.Codec, emptyBlock(), tinyChainSpec);
    const header = WithHash.new(Bytes.zero(HASH_SIZE).asOpaque<HeaderHash>(), block.header.view());
    const tickets = TicketsMessage.create({ epochIndex: tryAsEpoch(3), tickets: [] });

    let secondHeaderReceived: typeof header | null = null;
    let secondTicketsReceived: TicketsMessage | null = null;
    let secondReplacementReceived: TicketsMessage | null = null;

    worker.offline.announcedHeaders.on(() => {
      throw new Error("header observer failed");
    });
    worker.offline.announcedHeaders.on((value) => {
      secondHeaderReceived = value;
    });
    worker.offline.announcedTickets.on(() => {
      throw new Error("tickets observer failed");
    });
    worker.offline.announcedTickets.on((value) => {
      secondTicketsReceived = value;
    });
    worker.offline.ticketPoolReplacements.on(() => {
      throw new Error("replacement observer failed");
    });
    worker.offline.ticketPoolReplacements.on((value) => {
      secondReplacementReceived = value;
    });

    await worker.network.sendNewHeader(header);
```
