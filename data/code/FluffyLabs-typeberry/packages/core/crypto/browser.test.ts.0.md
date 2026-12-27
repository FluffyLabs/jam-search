---
type: page
content_kind: code
url: >-
  https://github.com/FluffyLabs/typeberry/blob/main/packages/core/crypto/browser.test.ts#L1-L18
title: packages/core/crypto/browser.test.ts
site: github.com/FluffyLabs/typeberry
created_at: '2026-12-26T00:27:49Z'
last_modified: '2026-12-26T00:27:49Z'
chunk_index: 0
chunk_total: 1
content_sha: 00cea518e1e70d48533d3f58119f008886c5f97ba878d3318a7dd355dd5f9097
language: typescript
---
`packages/core/crypto/browser.test.ts` (lines 1–18)

```typescript
import assert from "node:assert";
import { describe, it } from "node:test";
import * as bandersnatch from "./bandersnatch.js";
import * as browser from "./browser.js";
import * as ed25519 from "./ed25519.js";

describe("browser-safe crypto constants", () => {
  it("match their canonical implementation values", () => {
    assert.strictEqual(browser.ED25519_PRIV_KEY_BYTES, ed25519.ED25519_PRIV_KEY_BYTES);
    assert.strictEqual(browser.ED25519_KEY_BYTES, ed25519.ED25519_KEY_BYTES);
    assert.strictEqual(browser.ED25519_SIGNATURE_BYTES, ed25519.ED25519_SIGNATURE_BYTES);
    assert.strictEqual(browser.BANDERSNATCH_KEY_BYTES, bandersnatch.BANDERSNATCH_KEY_BYTES);
    assert.strictEqual(browser.BANDERSNATCH_VRF_SIGNATURE_BYTES, bandersnatch.BANDERSNATCH_VRF_SIGNATURE_BYTES);
    assert.strictEqual(browser.BANDERSNATCH_RING_ROOT_BYTES, bandersnatch.BANDERSNATCH_RING_ROOT_BYTES);
    assert.strictEqual(browser.BANDERSNATCH_PROOF_BYTES, bandersnatch.BANDERSNATCH_PROOF_BYTES);
    assert.strictEqual(browser.BLS_KEY_BYTES, bandersnatch.BLS_KEY_BYTES);
  });
});
```
