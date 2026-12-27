---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/workers/api/channel.ts#L107-L173
title: packages/workers/api/channel.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 1
chunk_total: 2
content_sha: 8b32310b0ccf324f4fb0cc42d3bcf86545825bf81c71bc3be22f2fc2b2f6226f
language: typescript
---
`packages/workers/api/channel.ts` (lines 107–173)

```typescript
              data: message,
            });
          } catch (postError) {
            logger.error`Error while sending error response for ${key} (${responseId}): ${postError}`;
          }
        }
      });
    };
  }

  _createSender(key: string, val: MessageCodecs<unknown, unknown>) {
    return (data: unknown): Promise<unknown> => {
      if (this.closeError !== null) {
        return Promise.reject(this.closeError);
      }
      this.nextResponseId++;
      const responseId = `${key}:${this.nextResponseId}`;
      const errorResponseId = `${responseId}:error`;

      return new Promise((resolve, reject) => {
        let unsubOk: () => void = () => {};
        let unsubErr: () => void = () => {};
        const cleanup = () => {
          this.pendingPromises.delete(onCloseReject);
          unsubOk();
          unsubErr();
        };
        const onCloseReject = (err: Error) => {
          cleanup();
          reject(err);
        };

        this.pendingPromises.add(onCloseReject);
        // attach response listeners first
        unsubOk = this.port.once(responseId, val.response, (msg) => {
          cleanup();
          resolve(msg.data);
        });
        unsubErr = this.port.once(errorResponseId, codec.string, (msg) => {
          cleanup();
          reject(new Error(msg.data));
        });

        // send message to the port
        this.port.postMessage(key, val.request, {
          responseId,
          data,
        });
      });
    };
  }

  destroy() {
    this.port.close();
  }
}

function capitalize<T extends string>(k: T): Capitalize<T> {
  if (k.length === 0) {
    return k as Capitalize<T>;
  }
  return (k.charAt(0).toUpperCase() + k.slice(1)) as Capitalize<T>;
}

function isMessageCodecs(val: unknown): val is MessageCodecs<unknown, unknown> {
  return val !== null && typeof val === "object" && "request" in val && "response" in val;
}
```
