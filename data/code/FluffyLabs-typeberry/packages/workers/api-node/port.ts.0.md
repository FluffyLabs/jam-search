---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/workers/api-node/port.ts#L1-L135
title: packages/workers/api-node/port.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 2
content_sha: da8a85caf9a66ba0bd6559a2ed8f6cf945f809dce29244878ef4571f15c3b479
language: typescript
---
`packages/workers/api-node/port.ts` (lines 1–135)

```typescript
import EventEmitter from "node:events";
import { type MessagePort, type Transferable, threadId } from "node:worker_threads";
import { type Codec, Decoder, Encoder } from "@typeberry/codec";
import type { ChainSpec } from "@typeberry/config";
import { Logger } from "@typeberry/logger";
import type { Envelope, Port } from "@typeberry/workers-api/port.js";

export type Message = {
  eventName: string;
  responseId: string;
  data: Uint8Array;
};
const MESSAGE_KEYS: (keyof Message)[] = ["eventName", "responseId", "data"];

const logger = Logger.new(import.meta.filename, "workers/api");
/** Transferable representation of a `ThreadPort`. */
export type TransferablePort = {
  threadId: number;
  port: MessagePort;
};
export class ThreadPort implements Port {
  static pair(spec: ChainSpec): [ThreadPort, ThreadPort] {
    const { port1, port2 } = new MessageChannel();

    return [ThreadPort.new(spec, port1), ThreadPort.new(spec, port2)];
  }

  public readonly threadId = threadId;
  private readonly events = new EventEmitter();
  private readonly pendingMessages = new Map<string, Message[]>();
  private readonly closeCallbacks = new Set<(e: Error) => void>();
  private isClosed = false;

  static new(spec: ChainSpec, port: MessagePort) {
    return new ThreadPort(spec, port);
  }

  private constructor(
    private readonly spec: ChainSpec,
    private readonly port: MessagePort,
  ) {
    this.port.on("error", (err) => {
      this.handleClose(err instanceof Error ? err : new Error(String(err)));
    });
    this.port.on("close", () => {
      this.handleClose(new Error("closing channel"));
    });
    this.port.on("message", (input: unknown) => {
      if (this.isClosed) {
        return;
      }
      if (!isMessage(input)) {
        logger.error`Received a malformed data from another thread: ${input}`;
        return;
      }

      const { eventName, responseId, data } = input;
      if (this.events.listeners(eventName).length === 0) {
        this.queuePending(input);
        return;
      }
      this.events.emit(eventName, responseId, data);
    });
  }

  static fromTransferable(spec: ChainSpec, { port }: TransferablePort) {
    return new ThreadPort(spec, port);
  }

  intoTransferable(): TransferablePort {
    return { threadId: this.threadId, port: this.port };
  }

  close(): void {
    try {
      this.handleClose(new Error("closing channel"));
    } finally {
      this.port.close();
    }
  }

  private createListener<T>(codec: Codec<T>, callback: (msg: Envelope<T>) => void) {
    return (responseId: string, data: Uint8Array) => {
      let decoded: T;
      try {
        decoded = Decoder.decodeObject(codec, data, this.spec);
      } catch (e) {
        logger.error`Unable to decode expected from thread: ${"name" in codec ? codec.name : codec}: ${e}`;
        return;
      }
      try {
        callback({ responseId, data: decoded });
      } catch (e) {
        logger.error`Error while processing thread message: ${e}`;
        throw e;
      }
    };
  }

  onClose(callback: (e: Error) => void): void {
    if (this.isClosed) {
      callback(new Error("closing channel"));
      return;
    }
    this.closeCallbacks.add(callback);
  }

  private handleClose(err: Error): void {
    if (this.isClosed) {
      return;
    }
    this.isClosed = true;
    const callbacks = Array.from(this.closeCallbacks);
    this.closeCallbacks.clear();
    this.pendingMessages.clear();
    this.events.removeAllListeners();
    for (const callback of callbacks) {
      try {
        callback(err);
      } catch (e) {
        logger.error`Error while handling channel close: ${e}`;
      }
    }
  }

  on<T>(event: string, codec: Codec<T>, callback: (msg: Envelope<T>) => void): () => void {
    const listener = this.createListener(codec, callback);
    this.events.on(event, listener);
    this.flushPending(event, listener);

    return () => {
      this.events.off(event, listener);
    };
  }

```
