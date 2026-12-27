---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/networking-offline/index.ts#L1-L107
title: packages/jam/networking-offline/index.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 3
content_sha: 21c10ea79e19303f9b41e5cbc6804c1efff72f548f8999e20c7fd244ac488a06
language: typescript
---
`packages/jam/networking-offline/index.ts` (lines 1–107)

```typescript
import type { BlockView, HeaderHash, HeaderView } from "@typeberry/block";
import { SignedTicket } from "@typeberry/block/tickets.js";
import { Bytes } from "@typeberry/bytes";
import {
  type AuthorshipComms,
  protocol as authorshipProtocol,
  type NetworkingComms,
} from "@typeberry/comms-authorship-network/protocol.js";
import { TicketsMessage } from "@typeberry/comms-authorship-network/tickets-message.js";
import type { WithHash } from "@typeberry/hash";
import {
  type NetworkingApi,
  type NetworkingInternal,
  protocol as networkingProtocol,
} from "@typeberry/jam-network/messages.js";
import { Listener } from "@typeberry/listener";
import { Logger } from "@typeberry/logger";
import { Channel } from "@typeberry/workers-api/channel.js";
import { DirectPort, type Port } from "@typeberry/workers-api/port.js";
import { startSameThread } from "@typeberry/workers-api/protocol.js";

export {
  type AuthorshipComms,
  authorshipProtocol,
  type NetworkingApi,
  type NetworkingComms,
  type NetworkingInternal,
  TicketsMessage,
};

const logger = Logger.new(import.meta.filename, "networking-offline");

/**
 * Create the authorship-facing end of the authorship/networking protocol on `port`.
 *
 * External consumers can attach `setOnReceivedTickets`, `sendTickets`, and
 * `sendReplaceTicketPool` to this channel when connecting a custom authorship
 * implementation or test harness to {@link startOfflineNetworkingWorker}.
 */
export function createAuthorshipNetworkingComms(port: Port): NetworkingComms {
  return Channel.tx(authorshipProtocol, port);
}

/**
 * Programmatic handle for an offline networking worker.
 *
 * Inputs model messages received from peers. Events model messages which the
 * online networking worker would broadcast to peers.
 */
export class OfflineNetworking {
  /** Best-header announcements produced after successful imports. */
  readonly announcedHeaders = new Listener<WithHash<HeaderHash, HeaderView>>();
  /** Locally authored tickets which should be distributed to peers. */
  readonly announcedTickets = new Listener<TicketsMessage>();
  /** Authoritative ticket-pool snapshots produced on epoch boundaries. */
  readonly ticketPoolReplacements = new Listener<TicketsMessage>();
  private _lastTicketPoolReplacement: TicketsMessage | null = null;
  private isFinished = false;

  /**
   * Most recent authoritative ticket-pool snapshot received from authorship.
   *
   * Stored so callers can still read an initial snapshot even if authorship
   * sent it before listeners were attached to {@link ticketPoolReplacements}.
   */
  get lastTicketPoolReplacement(): TicketsMessage | null {
    return this._lastTicketPoolReplacement;
  }

  private constructor(
    private readonly networkingComms: NetworkingInternal,
    private readonly authorshipComms: AuthorshipComms,
    /** Resolves after the offline networking protocol has finished. */
    readonly finished: Promise<void>,
  ) {}

  static start(networkingComms: NetworkingInternal, authorshipComms: AuthorshipComms): OfflineNetworking {
    let finish: () => void = () => {};
    const finished = new Promise<void>((resolve) => {
      finish = resolve;
    });
    const offline = new OfflineNetworking(networkingComms, authorshipComms, finished);

    networkingComms.setOnNewHeader(async (header) => {
      if (offline.isFinished) {
        return;
      }
      emitSafely(offline.announcedHeaders, header, "announcedHeaders");
    });
    networkingComms.setOnFinish(async () => {
      if (offline.isFinished) {
        return;
      }
      offline.isFinished = true;
      try {
        markDoneSafely(offline.announcedHeaders, "announcedHeaders");
        markDoneSafely(offline.announcedTickets, "announcedTickets");
        markDoneSafely(offline.ticketPoolReplacements, "ticketPoolReplacements");
      } finally {
        finish();
      }
    });

    authorshipComms.setOnTickets(async (tickets) => {
      if (offline.isFinished) {
        return;
      }
```
