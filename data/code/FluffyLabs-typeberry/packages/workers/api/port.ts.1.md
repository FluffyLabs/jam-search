---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/workers/api/port.ts#L128-L184
title: packages/workers/api/port.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 1
chunk_total: 2
content_sha: 2e915639a1e15295afd7d98c00be685e85bbd603a3e1826cccfd1f9fe6396f07
language: typescript
---
`packages/workers/api/port.ts` (lines 128–184)

```typescript
    if (this.outbound.events.listenerCount(event) === 0) {
      this.queuePending(event, msg);
      return;
    }
    this.outbound.events.emit(event, msg);
  }

  close() {
    this.closeState(this.inbound);
    this.closeState(this.outbound);
  }

  private queuePending(event: string, msg: Envelope<unknown>) {
    const pending = this.outbound.pendingMessages.get(event) ?? [];
    pending.push(msg);
    this.outbound.pendingMessages.set(event, pending);
  }

  private flushPending(event: string, trigger: (args: unknown) => void) {
    const pending = this.inbound.pendingMessages.get(event);
    if (pending === undefined) {
      return;
    }
    this.inbound.pendingMessages.delete(event);
    for (const msg of pending) {
      trigger(msg);
    }
  }

  private closeState(state: PortState) {
    if (state.isClosed) {
      return;
    }
    state.isClosed = true;
    const callbacks = Array.from(state.closeCallbacks);
    state.closeCallbacks.clear();
    state.events.removeAllListeners();
    state.pendingMessages.clear();
    const err = new Error("closing channel");
    for (const callback of callbacks) {
      try {
        callback(err);
      } catch (e) {
        logger.error`Error while handling channel close: ${e}`;
      }
    }
  }
}

function createPortState(): PortState {
  return {
    events: new EventEmitter(),
    pendingMessages: new Map<string, Envelope<unknown>[]>(),
    closeCallbacks: new Set<(e: Error) => void>(),
    isClosed: false,
  };
}
```
