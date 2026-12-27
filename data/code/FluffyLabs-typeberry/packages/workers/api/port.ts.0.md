---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/workers/api/port.ts#L1-L136
title: packages/workers/api/port.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 2
content_sha: 6c8dfd661bcf0b98d587a74fdf9e5507970c3325a2a6e15bfff12662f8ff0628
language: typescript
---
`packages/workers/api/port.ts` (lines 1–136)

```typescript
import type { Codec } from "@typeberry/codec";
import { Logger } from "@typeberry/logger";
import { EventEmitter } from "eventemitter3";

const logger = Logger.new(import.meta.filename, "workers/api");

/**
 * Our specific message envelope.
 *
 * Since we will be implementing request-response protocol,
 * we include an extra field of `responseId` event that
 * should be used to listen to responses (if expected).
 */
export type Envelope<T> = {
  responseId: string;
  data: T;
};

/**
 * Message passing abstraction using JAM-codec for serialization (when necessary).
 *
 * Can be used to communicate between worker threads.
 */
export interface Port {
  /** Optional thread id. */
  readonly threadId: number;

  /** Attach a callback to be triggered when the port is being closed (via error or not). */
  onClose(callback: (e: Error) => void): void;

  /**
   * Attach event listener for particular event.
   *
   * Returns a function that can be called to unsubscribe.
   */
  on<T>(event: string, codec: Codec<T>, callback: (msg: Envelope<T>) => void): () => void;

  /**
   * Attach one-time event listener for particular event.
   *
   * Returns a function that can be called to unsubscribe.
   */
  once<T>(event: string, codec: Codec<T>, callback: (msg: Envelope<T>) => void): () => void;

  /** Post a message to the port that should be received on the other end. */
  postMessage<T>(event: string, codec: Codec<T>, msg: Envelope<T>): void;

  /** Destroy the communication channel. */
  close(): void;
}

type PortState = {
  events: EventEmitter;
  pendingMessages: Map<string, Envelope<unknown>[]>;
  closeCallbacks: Set<(e: Error) => void>;
  isClosed: boolean;
};

/**
 * A message-passing port that is directly connected to another end.
 *
 * Direct connection means, that both `tx` and `rx` exist in the same worker thread,
 * so there is no need for any serialization - we simply pass the data.
 */
export class DirectPort implements Port {
  readonly threadId = 0;

  /** Create a pair of symmetrical inter-connected ports. */
  static pair(): [DirectPort, DirectPort] {
    const left = createPortState();
    const right = createPortState();
    return [new DirectPort(left, right), new DirectPort(right, left)];
  }

  private constructor(
    private readonly inbound: PortState,
    private readonly outbound: PortState,
  ) {}

  onClose(callback: (e: Error) => void): void {
    if (this.inbound.isClosed) {
      callback(new Error("closing channel"));
      return;
    }
    this.inbound.closeCallbacks.add(callback);
  }

  on<T>(event: string, _codec: Codec<T>, callback: (msg: Envelope<T>) => void): () => void {
    const trigger = (args: unknown) => {
      // we simply cast the args, since there is no encoding involved.
      callback(args as Envelope<T>);
    };
    this.inbound.events.on(event, trigger);
    this.flushPending(event, trigger);

    return () => {
      this.inbound.events.off(event, trigger);
    };
  }

  once<T>(event: string, _codec: Codec<T>, callback: (msg: Envelope<T>) => void): () => void {
    const trigger = (args: unknown) => {
      // we simply cast the args, since there is no encoding involved.
      callback(args as Envelope<T>);
    };

    const pending = this.inbound.pendingMessages.get(event);
    const pendingMessage = pending?.shift();
    if (pending?.length === 0) {
      this.inbound.pendingMessages.delete(event);
    }
    if (pendingMessage !== undefined) {
      trigger(pendingMessage);
      return () => {};
    }

    this.inbound.events.once(event, trigger);

    return () => {
      this.inbound.events.off(event, trigger);
    };
  }

  postMessage<T>(event: string, _codec: Codec<T>, msg: Envelope<T>): void {
    if (this.outbound.isClosed) {
      return;
    }
    if (this.outbound.events.listenerCount(event) === 0) {
      this.queuePending(event, msg);
      return;
    }
    this.outbound.events.emit(event, msg);
  }

  close() {
    this.closeState(this.inbound);
```
