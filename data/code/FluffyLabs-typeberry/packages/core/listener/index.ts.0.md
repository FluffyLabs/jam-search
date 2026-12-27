---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/listener/index.ts#L1-L93
title: packages/core/listener/index.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 4d327915e92909295caec19939576ca93e3347d6fc37d92011ae7bdb6552eff2
language: typescript
---
`packages/core/listener/index.ts` (lines 1–93)

```typescript
type Subscription<T> = {
  listener: (d: T) => void;
  once: boolean;
  called: boolean;
};

/** A typed version of event emitter. */
export class Listener<T> {
  private readonly listeners: Subscription<T>[] = [];
  private readonly doneListeners: (() => void)[] = [];

  emit(data: T, onError?: (error: unknown) => void) {
    const snapshot = this.listeners.slice();
    for (const subscription of snapshot) {
      if (subscription.once) {
        if (subscription.called) {
          continue;
        }
        subscription.called = true;
        const index = this.listeners.indexOf(subscription);
        if (index !== -1) {
          this.listeners.splice(index, 1);
        }
      }
      if (onError === undefined) {
        subscription.listener(data);
      } else {
        try {
          subscription.listener(data);
        } catch (e) {
          onError(e);
        }
      }
    }
  }

  on(listener: (d: T) => void) {
    this.listeners.push({ listener, once: false, called: false });
    return this;
  }

  /** Remove the most recently added matching registration for `listener`. */
  off(listener: (d: T) => void) {
    for (let i = this.listeners.length - 1; i >= 0; i--) {
      if (this.listeners[i].listener === listener) {
        this.listeners.splice(i, 1);
        break;
      }
    }
    return this;
  }

  once(listener: (d: T) => void) {
    this.listeners.push({ listener, once: true, called: false });
    return this;
  }

  onceDone(listener: () => void) {
    this.doneListeners.push(listener);
    return this;
  }

  markDone(onError?: (error: unknown) => void) {
    const snapshot = this.doneListeners.slice();
    this.doneListeners.length = 0;
    try {
      for (const listener of snapshot) {
        if (onError === undefined) {
          listener();
        } else {
          try {
            listener();
          } catch (e) {
            onError(e);
          }
        }
      }
    } finally {
      this.listeners.length = 0;
      this.doneListeners.length = 0;
    }
  }

  /** Return a callback that will emit events. */
  callbackHandler(): (req: T) => Promise<void> {
    return async (req) => {
      // to avoid deadlocks and since we don't care about that signal,
      // we simply return the response immediately and process the emitting
      // later
      globalThis.setTimeout(() => this.emit(req), 0);
    };
  }
}
```
