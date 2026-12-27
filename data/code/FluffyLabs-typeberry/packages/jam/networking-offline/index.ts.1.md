---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/networking-offline/index.ts#L98-L212
title: packages/jam/networking-offline/index.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 1
chunk_total: 3
content_sha: 6882fd38d1a498009f6fb6314295e5ca3ab6b8e6ceda4e6af4445a631825086d
language: typescript
---
`packages/jam/networking-offline/index.ts` (lines 98–212)

```typescript
        markDoneSafely(offline.ticketPoolReplacements, "ticketPoolReplacements");
      } finally {
        finish();
      }
    });

    authorshipComms.setOnTickets(async (tickets) => {
      if (offline.isFinished) {
        return;
      }
      emitSafely(offline.announcedTickets, tickets, "announcedTickets");
    });
    authorshipComms.setOnReplaceTicketPool(async (tickets) => {
      if (offline.isFinished) {
        return;
      }
      offline._lastTicketPoolReplacement = tickets;
      emitSafely(offline.ticketPoolReplacements, tickets, "ticketPoolReplacements");
    });

    return offline;
  }

  /** Submit one block as though it had been received from a peer. */
  async submitBlock(block: BlockView): Promise<void> {
    await this.submitBlocks([block]);
  }

  /** Submit a batch of blocks as though it had been received from peers. */
  async submitBlocks(blocks: BlockView[]): Promise<void> {
    this.assertActive();
    await this.networkingComms.sendBlocks([...blocks]);
  }

  /**
   * Submit tickets as though they had been received from a peer.
   *
   * The batch and signature bytes are copied on entry so later caller mutations
   * cannot corrupt in-flight validation over same-thread ports. The result is
   * the real authorship worker's validation decision for the complete batch.
   */
  async submitTickets(epochIndex: TicketsMessage["epochIndex"], tickets: SignedTicket[]): Promise<boolean> {
    this.assertActive();
    const isolatedTickets = tickets.map((ticket) =>
      SignedTicket.create({
        attempt: ticket.attempt,
        signature: Bytes.fromBlob(ticket.signature.raw.slice(), ticket.signature.length).asOpaque<
          SignedTicket["signature"]
        >(),
      }),
    );
    return await this.authorshipComms.sendReceivedTickets(
      TicketsMessage.create({ epochIndex, tickets: isolatedTickets }),
    );
  }

  private assertActive(): void {
    if (this.isFinished) {
      throw new Error("Offline networking has finished");
    }
  }
}

function emitSafely<T>(listener: Listener<T>, value: T, name: string): void {
  listener.emit(value, (e) => {
    logger.error`Observer error in ${name}: ${e}`;
  });
}

function markDoneSafely<T>(listener: Listener<T>, name: string): void {
  listener.markDone((e) => {
    logger.error`Observer error in ${name}.onceDone: ${e}`;
  });
}

export type OfflineNetworkingWorker = {
  /** Node-facing side of the standard networking-worker protocol. */
  network: NetworkingApi;
  /** Programmatic replacement for network peer traffic. */
  offline: OfflineNetworking;
  /** Stop the offline worker and close its channels. */
  finish(): Promise<void>;
};

/**
 * Start a same-thread networking worker controlled through {@link OfflineNetworking}.
 *
 * The optional authorship port may lead to either a same-thread or a worker-thread
 * authorship module, so persistent and in-memory nodes exercise the same APIs.
 * When omitted, an internal peer is attached that rejects submitted tickets by
 * returning `false`.
 */
export function startOfflineNetworkingWorker(authorshipPort?: Port): OfflineNetworkingWorker {
  const { api: network, internal } = startSameThread(networkingProtocol);
  let effectiveAuthorshipPort: Port;
  let defaultAuthorshipComms: NetworkingComms | null = null;
  if (authorshipPort !== undefined) {
    effectiveAuthorshipPort = authorshipPort;
  } else {
    const [networkingSide, authorshipSide] = DirectPort.pair();
    effectiveAuthorshipPort = networkingSide;
    defaultAuthorshipComms = createAuthorshipNetworkingComms(authorshipSide);
    defaultAuthorshipComms.setOnReceivedTickets(async () => false);
  }

  const authorshipComms = Channel.rx(authorshipProtocol, effectiveAuthorshipPort);
  const offline = OfflineNetworking.start(internal, authorshipComms);
  let finishPromise: Promise<void> | null = null;

  return {
    network,
    offline,
    finish: () => {
      if (finishPromise === null) {
        let resolveFinish!: () => void;
```
