---
type: page
url: 'https://github.com/jam-conformance/jam-fuzzing/issues/241'
title: >-
  Ancestry: send full ancestor headers so targets can run the lookup-anchor
  check (GP v0.8.1 eq. 11.38)
site: github.com/davxy/jam-conformance
created_at: '2026-12-11T21:48:01.000Z'
last_modified: '2026-12-11T21:48:01.000Z'
content_kind: issue
---

# Ancestry: send full ancestor headers so targets can run the lookup-anchor check (GP v0.8.1 eq. 11.38)

## Issue by @ascrivener

The fuzz-proto README (at 1b85472) says of `feature-ancestry`: "When this feature is disabled, the check described in the GP reference should also be skipped." The 0.8.1 example sessions offer features `0x2` only and send an empty ancestry list in `Initialize`. When the feature is enabled, each `AncestryItem` is a `(slot, header-hash)` pair. (Follows up #221.)

GP v0.8.1 §11.4.1, eq. 11.38, makes the check part of block validity. For every work-report context x it requires headers h, h′ in the ancestor set A with:
- h_T = x_lookupanchortime
- H(h) = x_lookupanchorhash
- h′_P = H(h)
- h′_R = x_lookupanchorpoststate

So the check reads the lookup anchor's child header: its parent hash and its prior state root. A `(slot, hash)` item is not enough to evaluate it. A target that skips the check, or that knows its ancestors only by slot and hash, accepts blocks the paper rejects.

Three sessions in the fuzzer's session format (tiny chain, dev keys). Each starts at genesis, so the target imports every ancestor itself. Blocks are at slots 1–3, and block 3 carries one correctly signed guarantee whose lookup anchor is block 1:

1. **anchor-ok**: the lookup anchor is real. Accepted.
   https://github.com/ascrivener/jam-lean/tree/dd4d46c9cb9dfccfa97fa618c5d25a07086f9a12/vectors/readings/session/N32e-anchor-ok
2. **anchor-forged**: x_lookupanchorhash is the hash of no header (slot within L, everything else valid). The paper rejects it: no h in A matches. A target that skips the check accepts it, with state root `0xf343b941f9049704811fbb1c460c8f5a081dd06b75fb944c2b0244adb2718bfc`.
   https://github.com/ascrivener/jam-lean/tree/dd4d46c9cb9dfccfa97fa618c5d25a07086f9a12/vectors/readings/session/N32e-anchor-forged
3. **anchor-postroot-wrong**: the hash and slot are block 1's, but x_lookupanchorpoststate is block 1's own prior state root instead of its child's. The paper rejects it: no h′ has h′_R = x_lookupanchorpoststate. A target that has only `(slot, hash)` accepts it, with state root `0xe749c47e6316192ce7e420b2c3b32efc5ce2e6a3834fb357844e993fe03a00cc`.
   https://github.com/ascrivener/jam-lean/tree/dd4d46c9cb9dfccfa97fa618c5d25a07086f9a12/vectors/readings/session/N32e-anchor-postroot-wrong

Each session has a short note next to its directory (`N32e-anchor-*.md`).

The ask:
- Carry full ancestor headers in `Initialize`: the last L, or at least back to the oldest lookup anchor the session uses, plus that anchor's child.
- Enable the feature in the sessions.
- Drop the README's advice to skip the check.

A target can then run eq. 11.38 as the paper states it, and sessions that start mid-chain stop rejecting valid blocks.


## Comment by @ascrivener

@davxy Any thoughts on this? Happy to put together a PR for the protocol changes if you agree with the proposed approach.


## Comment by @ascrivener

Since this was opened, two docs changed, and they now disagree about what a target skips without feature-ancestry:

• protocol/README.md (after #242): skip "the lookup-anchor age check". That is GP v0.8.1 eq. 11.37 (x_lookupanchortime ≥ H_T − L). It needs no ancestry at all: both slots are in the block, so every target can always run it.
• AGENTS.md (2e4d7f8): skip "the lookup-anchor check", so a target that rejects a block because it doesn't know the lookup-anchor header "has a fault". That is eq. 11.38, the ancestor-set condition (h, h′ ∈ A).

I'd suggest neither. Both ask targets to accept blocks the Gray Paper rejects, and conformance testing should check conformance to the paper. The sessions linked above show what a skip lets through: a lookup anchor that is no header, and a wrong lookup-anchor state root.

Every lookup-anchor condition in §11.4.1 can be checked if Initialize carries the full ancestor headers (the last L, or back to the oldest lookup anchor the session uses, plus that anchor's child). So the proposal stays as above: send full headers, enable the feature in sessions, and remove the skip rule from both docs. Happy to send that PR.
