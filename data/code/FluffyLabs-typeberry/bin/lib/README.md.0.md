---
type: page
content_kind: code
url: 'https://github.com/FluffyLabs/typeberry/blob/main/bin/lib/README.md#L1-L106'
title: bin/lib/README.md
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 4
content_sha: 00efdc922d49a34d7ae0bc7bdb1f8c0ec9d55b900e052099b550d351bc73adda
language: markdown
---
`bin/lib/README.md` (lines 1–106)

```markdown
# @typeberry/lib

Convenience package providing unified access to all Typeberry core packages.

## Overview

`@typeberry/lib` is a meta-package that re-exports all Typeberry modules through subpath imports. This simplifies imports when working with multiple Typeberry packages and ensures version compatibility across the entire stack.

All imports use the pattern `@typeberry/lib/<module>` to access individual packages with full ESM and CommonJS support.

## Usage

### Installation

```bash
npm install @typeberry/lib
```

### Importing

Instead of installing and importing individual packages:

```typescript
// Without @typeberry/lib - requires installing each package separately
import { Blake2b } from "@typeberry/hash";
import { Encoder } from "@typeberry/codec";
import { ed25519 } from "@typeberry/crypto";
```

Import directly from `@typeberry/lib` using subpath imports:

```typescript
// With @typeberry/lib - single package installation
import { Blake2b } from "@typeberry/lib/hash";
import { Encoder } from "@typeberry/lib/codec";
import { ed25519 } from "@typeberry/lib/crypto";

const blake2b = await Blake2b.createHasher();
const encoded = Encoder.encodeObject(schema, value);
const keypair = await ed25519.generateKeypair();
```

### Available Modules

The following modules are available as subpath imports (e.g., `@typeberry/lib/block`):

- `block` - Block structures and types
- `block-json` - JSON serialization for blocks
- `bytes` - Byte array utilities
- `codec` - JAM/GP codec implementation
- `collections` - Specialized data structures
- `config` - Configuration types
- `config-node` - Node configuration utilities
- `crypto` - Cryptographic primitives (Ed25519, Sr25519, BLS)
- `crypto-browser` - Browser-safe cryptographic sizes and opaque data types
- `database` - Database abstractions
- `erasure-coding` - Erasure coding implementation
- `fuzz-proto` - Fuzzing protocol support
- `hash` - Hashing functions (Blake2b, etc.)
- `importer` - Typeberry importer utilities
- `jam-host-calls` - JAM-specific host calls
- `json-parser` - JSON parsing utilities
- `logger` - Logging framework
- `mmr` - Merkle Mountain Range implementation
- `networking-offline` - Programmatically controlled offline JAM networking implementation
- `numbers` - Fixed-size numeric types
- `ordering` - Ordering and comparison utilities
- `pvm-host-calls` - PVM host call implementations
- `pvm-interface` - PVM interface and program utilities
- `pvm-interpreter` - PVM bytecode interpreter
- `shuffling` - Shuffling algorithms
- `state` - State management
- `state-json` - JSON serialization for state
- `state-merkleization` - State Merkleization
- `state-vectors` - State test vectors
- `transition` - State transition functions
- `trie` - Trie data structures
- `utils` - General utilities
- `workers-api` - Workers API utilities

### Browser-safe crypto metadata

Use `@typeberry/lib/crypto-browser` when browser code only needs encoded
cryptographic sizes or opaque key and signature types:

```typescript
import { ED25519_SIGNATURE_BYTES } from "@typeberry/lib/crypto-browser";
import type { Ed25519Signature } from "@typeberry/lib/crypto-browser";
```

This entry point does not load signing, verification, native bindings, or WASM
initialization. Use `@typeberry/lib/crypto` when those operations are required.

### Offline networking controller

The offline networking module is a browser-safe implementation of the standard
networking-worker protocol. A node host can wire its `network` endpoint to an
importer and best-header source, while callers control peer traffic through
`offline`:

<!-- example-code:networking-offline -->
```typescript
import { createAuthorshipNetworkingComms, startOfflineNetworkingWorker } from "@typeberry/lib/networking-offline";
import { Block, emptyBlock, reencodeAsView, tryAsEpoch } from "@typeberry/lib/block";
import { Bytes } from "@typeberry/lib/bytes";
import { tinyChainSpec } from "@typeberry/lib/config";
```
