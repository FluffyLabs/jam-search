---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/workers/jam-network/protocol.ts#L1-L39
title: packages/workers/jam-network/protocol.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 46374cdb97729c11a4271897bb484250505b6b59099d336a4211744b9f6b614a
language: typescript
---
`packages/workers/jam-network/protocol.ts` (lines 1–39)

```typescript
import type { HeaderHash } from "@typeberry/block";
import { type CodecRecord, codec } from "@typeberry/codec";
import { ED25519_PRIV_KEY_BYTES, type Ed25519SecretSeed } from "@typeberry/crypto";
import { HASH_SIZE } from "@typeberry/hash";
import type { U16 } from "@typeberry/numbers";
import { WithDebug } from "@typeberry/utils";

export type { NetworkingApi, NetworkingInternal } from "./messages.js";
export { protocol } from "./messages.js";

/** Network-specific worker initialisatation. */
export class NetworkingConfig extends WithDebug {
  static Codec = codec.Class(NetworkingConfig, {
    genesisHeaderHash: codec.bytes(HASH_SIZE).asOpaque<HeaderHash>(),
    key: codec.bytes(ED25519_PRIV_KEY_BYTES).asOpaque<Ed25519SecretSeed>(),
    host: codec.string,
    port: codec.u16,
    bootnodes: codec.sequenceVarLen(codec.string),
  });

  static create({ genesisHeaderHash, key, host, port, bootnodes }: CodecRecord<NetworkingConfig>) {
    return new NetworkingConfig(genesisHeaderHash, key, host, port, bootnodes);
  }

  private constructor(
    /** Genesis header hash. */
    public readonly genesisHeaderHash: HeaderHash,
    /** Ed25519 private key. */
    public readonly key: Ed25519SecretSeed,
    /** Host to bind the networking to. */
    public readonly host: string,
    /** Port to bind the networking to. */
    public readonly port: U16,
    /** List of bootnode addresses. */
    public readonly bootnodes: string[],
  ) {
    super();
  }
}
```
