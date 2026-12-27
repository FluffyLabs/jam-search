---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/networking-offline/index.test.ts#L177-L284
title: packages/jam/networking-offline/index.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 2
chunk_total: 5
content_sha: 3ae3d3a1112bc1eddfa5518266d02aeee4dfa5b5858f98f6d844427c456313ba
language: typescript
---
`packages/jam/networking-offline/index.test.ts` (lines 177–284)

```typescript
      throw new Error("replacement observer failed");
    });
    worker.offline.ticketPoolReplacements.on((value) => {
      secondReplacementReceived = value;
    });

    await worker.network.sendNewHeader(header);
    await authorship.sendTickets(tickets);
    await authorship.sendReplaceTicketPool(tickets);

    assert.strictEqual(secondHeaderReceived, header);
    assert.strictEqual(secondTicketsReceived, tickets);
    assert.strictEqual(secondReplacementReceived, tickets);

    worker.network.setOnBlocks(async () => {
      throw new Error("importer failed");
    });
    await assert.rejects(worker.offline.submitBlock(block), /importer failed/);

    const doneEvents: string[] = [];
    worker.offline.announcedHeaders.onceDone(() => {
      doneEvents.push("headers-1");
      throw new Error("headers onceDone failed");
    });
    worker.offline.announcedHeaders.onceDone(() => {
      doneEvents.push("headers-2");
    });
    worker.offline.announcedTickets.onceDone(() => {
      doneEvents.push("tickets");
    });
    worker.offline.ticketPoolReplacements.onceDone(() => {
      doneEvents.push("replacements");
    });

    await worker.finish();
    assert.deepStrictEqual(doneEvents, ["headers-1", "headers-2", "tickets", "replacements"]);
    authorship.destroy();
  });

  it("returns the same promise when finish() is called re-entrantly from onceDone", async () => {
    const worker = startOfflineNetworkingWorker();
    let reentrantPromise: Promise<void> | null = null;
    worker.offline.announcedHeaders.onceDone(() => {
      reentrantPromise = worker.finish();
    });

    const firstPromise = worker.finish();
    assert.strictEqual(reentrantPromise, firstPromise);
    await firstPromise;
  });

  it("rejects in-flight submitTickets on finish() for both DirectPort and ThreadPort", async () => {
    for (const [networkingPort, authorshipPort] of [DirectPort.pair(), ThreadPort.pair(tinyChainSpec)]) {
      const worker = startOfflineNetworkingWorker(networkingPort);
      const authorship = createAuthorshipNetworkingComms(authorshipPort);

      let notifyStarted!: () => void;
      const started = new Promise<void>((resolve) => {
        notifyStarted = resolve;
      });
      let releaseValidation!: () => void;
      const validationGate = new Promise<void>((resolve) => {
        releaseValidation = resolve;
      });

      authorship.setOnReceivedTickets(async () => {
        notifyStarted();
        await validationGate;
        return true;
      });

      const inFlight = worker.offline.submitTickets(tryAsEpoch(4), []);
      await started;
      await worker.finish();
      releaseValidation();

      await assert.rejects(inFlight, /closing channel/);
      authorship.destroy();
    }
  });

  it("captures an initial ticket pool snapshot sent before worker startup", async () => {
    const [networkingPort, authorshipPort] = DirectPort.pair();
    const authorship = createAuthorshipNetworkingComms(authorshipPort);
    const snapshot = TicketsMessage.create({ epochIndex: tryAsEpoch(5), tickets: [makeSignedTicket(0, 0x11)] });

    const sent = authorship.sendReplaceTicketPool(snapshot);
    const worker = startOfflineNetworkingWorker(networkingPort);
    await sent;

    assert.strictEqual(worker.offline.lastTicketPoolReplacement, snapshot);
    await worker.finish();
    authorship.destroy();
  });

  it("guards direct OfflineNetworking handlers against duplicate finish and post-finish messages", async () => {
    const { api: network, internal } = startSameThread(networkingProtocol);
    const [networkingPort, authorshipPort] = DirectPort.pair();
    const authorshipRx = Channel.rx(authorshipProtocol, networkingPort);
    const authorshipTx = createAuthorshipNetworkingComms(authorshipPort);
    const offline = OfflineNetworking.start(internal, authorshipRx);

    let doneCount = 0;
    offline.announcedHeaders.onceDone(() => {
      doneCount++;
    });

    await network.sendFinish();
```
