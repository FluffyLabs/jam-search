---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/workers/api/channel.ts#L1-L113
title: packages/workers/api/channel.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 2
content_sha: f47edc6946002dc0aeccce26fa7442fde80f5b7e32e5b5074b7b85b13a1dd57b
language: typescript
---
`packages/workers/api/channel.ts` (lines 1–113)

```typescript
import { codec } from "@typeberry/codec";
import { Logger } from "@typeberry/logger";
import { check } from "@typeberry/utils/debug.js";
import type { Port } from "./port.js";
import type {
  Destroy,
  HandlerKey,
  Handlers,
  LousyProtocol,
  MessageCodecs,
  Rx,
  SenderKey,
  Senders,
  Tx,
} from "./types.js";

const logger = Logger.new(import.meta.filename, "workers");

/**
 * Wraps a protocol definition and a communication port into a properly
 * typed communication channel.
 */
export class Channel {
  /** Create receiving end of the channel (i.e. handling messages `toWorker`). */
  static rx<To, From>(protocol: LousyProtocol<To, From>, port: Port): Rx<To, From> {
    return Channel.new(protocol, port);
  }

  /** Create transmitting end of the channel (i.e. handling messages `fromWorker`). */
  static tx<To, From>(protocol: LousyProtocol<To, From>, port: Port): Tx<To, From> {
    const { name, toWorker, fromWorker } = protocol;
    return Channel.new({ name, toWorker: fromWorker, fromWorker: toWorker }, port);
  }

  static new<To, From>(protocol: LousyProtocol<To, From>, port: Port): Handlers<To> & Senders<From> & Destroy {
    const channel = new Channel(port);
    // biome-ignore lint/suspicious/noExplicitAny: we dynamically add methods, so that's expected
    const untyped = channel as any;

    // create handlers for incoming requests
    for (const [k, val] of Object.entries(protocol.toWorker)) {
      const key = `${protocol.name}:${String(k)}`;
      if (isMessageCodecs(val)) {
        // NOTE: has to match `Handlers` type definition.
        const typedKey: HandlerKey<string> = `setOn${capitalize(k)}`;
        untyped[typedKey] = channel._createRequestHandler(key, val);
      } else {
        throw new Error(`${key} does not contain message codecs.`);
      }
    }

    // create sender methods for outgoing requests
    for (const [k, val] of Object.entries(protocol.fromWorker)) {
      const key = `${protocol.name}:${String(k)}`;
      if (isMessageCodecs(val)) {
        // NOTE: has to match `Senders` type definition.
        const typedKey: SenderKey<string> = `send${capitalize(k)}`;
        untyped[typedKey] = channel._createSender(key, val);
      } else {
        throw new Error(`${key} does not contain message codecs.`);
      }
    }

    return untyped;
  }

  private nextResponseId = 0;
  private closeError: Error | null = null;
  private readonly pendingPromises: Set<(err: Error) => void> = new Set();

  private constructor(private readonly port: Port) {
    // add general error handler that will reject all pending promises.
    port.onClose((e: Error) => {
      this.closeError = e;
      const pending = Array.from(this.pendingPromises);
      this.pendingPromises.clear();
      for (const rejectPending of pending) {
        rejectPending(e);
      }
    });
  }

  _createRequestHandler(key: string, val: MessageCodecs<unknown, unknown>) {
    let isAttached = false;

    return (handler: (req: unknown) => Promise<unknown>) => {
      check`${isAttached === false} handler for ${key} can be added only once!`;
      isAttached = true;

      // listen to request incoming to worker
      this.port.on(key, val.request, async ({ responseId, data }) => {
        try {
          // handle them
          const response = await handler(data);

          // and send response back on dedicated event
          this.port.postMessage(responseId, val.response, {
            responseId,
            data: response,
          });
        } catch (e) {
          logger.error`Error while handling ${key} (${responseId}): ${e}`;
          const message = e instanceof Error ? e.message : String(e);
          try {
            this.port.postMessage(`${responseId}:error`, codec.string, {
              responseId,
              data: message,
            });
          } catch (postError) {
            logger.error`Error while sending error response for ${key} (${responseId}): ${postError}`;
          }
        }
      });
```
