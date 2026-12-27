---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/workers/api-node/port.ts#L127-L199
title: packages/workers/api-node/port.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 1
chunk_total: 2
content_sha: 79e374b599a5596dc38838a6a174baa2da8ff1ffc0fd728264847e27afc63b6e
language: typescript
---
`packages/workers/api-node/port.ts` (lines 127–199)

```typescript
    const listener = this.createListener(codec, callback);
    this.events.on(event, listener);
    this.flushPending(event, listener);

    return () => {
      this.events.off(event, listener);
    };
  }

  once<T>(event: string, codec: Codec<T>, callback: (msg: Envelope<T>) => void): () => void {
    const listener = this.createListener(codec, callback);

    const pending = this.pendingMessages.get(event);
    const pendingMessage = pending?.shift();
    if (pending?.length === 0) {
      this.pendingMessages.delete(event);
    }
    if (pendingMessage !== undefined) {
      listener(pendingMessage.responseId, pendingMessage.data);
      return () => {};
    }

    this.events.once(event, listener);

    return () => {
      this.events.off(event, listener);
    };
  }

  postMessage<T>(event: string, codec: Codec<T>, msg: Envelope<T>): void {
    const encoded = Encoder.encodeObject(codec, msg.data, this.spec);
    const message: Message = {
      eventName: event,
      responseId: msg.responseId,
      data: encoded.raw,
    };
    // casting to transferable is safe here, since we know that encoder
    // always returns owned uint8arrays.
    this.port.postMessage(message, [encoded.raw.buffer as unknown as Transferable]);
  }

  private queuePending(msg: Message) {
    const pending = this.pendingMessages.get(msg.eventName) ?? [];
    pending.push(msg);
    this.pendingMessages.set(msg.eventName, pending);
  }

  private flushPending(event: string, listener: (responseId: string, data: Uint8Array) => void) {
    const pending = this.pendingMessages.get(event);
    if (pending === undefined) {
      return;
    }
    this.pendingMessages.delete(event);
    for (const msg of pending) {
      listener(msg.responseId, msg.data);
    }
  }
}

function isMessage(data: unknown): data is Message {
  const isObject = data !== null && typeof data === "object";
  if (!isObject) {
    return false;
  }

  for (const k of MESSAGE_KEYS) {
    if (!(k in data)) {
      return false;
    }
  }

  return true;
}
```
