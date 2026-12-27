---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/jam/rpc/test/e2e.ts#L189-L334
title: packages/jam/rpc/test/e2e.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 2
chunk_total: 4
content_sha: 00a4e9fd970f8f5b56bece5476e4340f9323227cfe3bd77a3bec168443eedb0e
language: typescript
---
`packages/jam/rpc/test/e2e.ts` (lines 189–334)

```typescript
    const socket = client.getSocket();

    socket.send(
      JSON.stringify({
        jsonrpc: JSON_RPC_VERSION,
        method: "unknownMethod",
        params: [],
        id: 1,
      }),
    );

    const message = await new Promise<string>((resolve) => {
      socket.on("message", (data) => {
        resolve(data.toString());
      });
    });

    assert.deepStrictEqual(JSON.parse(message), {
      jsonrpc: "2.0",
      error: { code: -32601, message: "Method not found: unknownMethod" },
      id: 1,
    });
  });

  it("server raises an error when more than necessary parameters are supplied", async () => {
    const bestBlock = await client.call("bestBlock");
    const socket = client.getSocket();

    socket.send(
      JSON.stringify({
        jsonrpc: JSON_RPC_VERSION,
        method: "stateRoot",
        params: [Buffer.from(bestBlock.header_hash).toString("base64"), 0],
        id: 1,
      }),
    );

    const message = await new Promise<string>((resolve) => {
      socket.on("message", (data) => {
        resolve(data.toString());
      });
    });

    assert.deepStrictEqual(JSON.parse(message), {
      jsonrpc: "2.0",
      error: { code: -32602, message: "Invalid params:\n[] Too big: expected array to have <=1 items" },
      id: 1,
    });
  });

  it("server raises an error when a parameter of the wrong type is supplied", async () => {
    const bestBlock = await client.call("bestBlock");
    const socket = client.getSocket();

    socket.send(
      JSON.stringify({
        jsonrpc: JSON_RPC_VERSION,
        method: "serviceData",
        params: [Buffer.from(bestBlock.header_hash).toString("base64"), "wrong argument"],
        id: 1,
      }),
    );

    const message = await new Promise<string>((resolve) => {
      socket.on("message", (data) => {
        resolve(data.toString());
      });
    });

    assert.deepStrictEqual(JSON.parse(message), {
      jsonrpc: "2.0",
      error: { code: -32602, message: "Invalid params:\n[1] Invalid input: expected number, received string" },
      id: 1,
    });
  });

  it("server raises an error when no parameters are supplied (even though necessary)", async () => {
    const socket = client.getSocket();

    socket.send(
      JSON.stringify({
        jsonrpc: JSON_RPC_VERSION,
        method: "stateRoot",
        id: 1,
      }),
    );

    const message = await new Promise<string>((resolve) => {
      socket.on("message", (data) => {
        resolve(data.toString());
      });
    });

    assert.deepStrictEqual(JSON.parse(message), {
      jsonrpc: "2.0",
      error: { code: -32602, message: "Invalid params:\n[] Too small: expected array to have >=1 items" },
      id: 1,
    });
  });

  it("server raises an error when some (not all) parameters are missing", async () => {
    const bestBlock = await client.call("bestBlock");
    const socket = client.getSocket();

    socket.send(
      JSON.stringify({
        jsonrpc: JSON_RPC_VERSION,
        method: "serviceData",
        params: [Buffer.from(bestBlock.header_hash).toString("base64")],
        id: 1,
      }),
    );

    const message = await new Promise<string>((resolve) => {
      socket.on("message", (data) => {
        resolve(data.toString());
      });
    });

    assert.deepStrictEqual(JSON.parse(message), {
      jsonrpc: "2.0",
      error: { code: -32602, message: "Invalid params:\n[] Too small: expected array to have >=2 items" },
      id: 1,
    });
  });

  it("server raises an error when an unimplemented method is called", async () => {
    const socket = client.getSocket();

    socket.send(
      JSON.stringify({
        jsonrpc: JSON_RPC_VERSION,
        method: "submitPreimage",
        params: [],
        id: 1,
      }),
    );

    const message = await new Promise<string>((resolve) => {
      socket.on("message", (data) => {
        resolve(data.toString());
      });
    });

    assert.deepStrictEqual(JSON.parse(message), {
      jsonrpc: "2.0",
```
