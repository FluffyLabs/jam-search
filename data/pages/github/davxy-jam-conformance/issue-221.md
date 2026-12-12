---
type: page
url: 'https://github.com/jam-conformance/jam-fuzzing/issues/221'
title: JamLean ∎
site: github.com/davxy/jam-conformance
created_at: '2026-11-25T12:10:44.000Z'
last_modified: '2026-11-25T12:10:44.000Z'
content_kind: issue
---

# JamLean ∎

## Issue by @ascrivener

Following @davxy's suggestion on my Fellowship evaluation, this issue tracks integrating jam-lean into the conformance fuzzing process.

### What it is
[jam-lean](https://github.com/ascrivener/jam-lean) is a Lean 4 model of JAM written only from Gray Paper v0.8.0. It is an executable specification, not a node. [jam-lean-target](https://github.com/ascrivener/jam-lean-target) wraps it as a fuzzer target (protocol v1), with all cryptography in plain Lean (Ed25519 ZIP-215, Bandersnatch IETF VRF, ring root, Ring VRF).

### Image
- `ghcr.io/ascrivener/jam-lean-target:latest` (public; every build is also tagged by commit, e.g. `:1badd90`)
- Standard target packaging, no extra command or env: `JAM_FUZZ`, `JAM_FUZZ_SPEC`, `JAM_FUZZ_DATA_PATH`, `JAM_FUZZ_SOCK_PATH`. It runs as any uid, listens on the socket and starts one fresh session per connection. A `targets.json` entry would be just `{"image": "ghcr.io/ascrivener/jam-lean-target:latest", "gp_version": "0.8.0"}`.
- Features: ancestry, fork, and the proposed refine extension (RefineBundle → WorkReport).

```
docker run --rm --init --user "$(id -u):$(id -g)" -v /tmp/jam_fuzz:/tmp/jam_fuzz \
  -e JAM_FUZZ=1 -e JAM_FUZZ_SPEC=tiny -e JAM_FUZZ_DATA_PATH=/tmp/jam_fuzz \
  -e JAM_FUZZ_SOCK_PATH=/tmp/jam_fuzz/fuzz.sock ghcr.io/ascrivener/jam-lean-target:latest
```

### Version
The model follows GP **v0.8.0 as released** (tag v0.8.0) and does not track later GP changes. Where the fuzzer follows post-0.8.0 changes (e.g. GP #533, #563; see #220), the target answers with the v0.8.0 behaviour, which shows up as a divergence. The same applies to refine: the erasure root uses v0.8.0's App. H (not GP #580), and a package that exports nothing gets an Error, since v0.8.0 leaves that case undefined (see GP #583). I'd like to agree how to version this. For example, the target could be tagged by GP release, or compared against fuzzer releases pinned to a GP commit.

### Known limitations
- `Initialize` states whose key-values hold service storage can't be loaded yet (the model keys storage by the unhashed key). A fix is in progress in jam-lean.
- `Initialize` ancestry items carry (slot, hash) only, so ancestry checks cover only headers imported during the session.
- The model favours faithfulness over speed: about 0.2–0.3 s per block on the tiny spec, and `Initialize` can take a few seconds (the ring root is computed in plain Lean).


Happy to discuss versioning and anything else needed for the integration here.



## Comment by @ascrivener

Update: the target now models GP 0.8.1.

- `ghcr.io/ascrivener/jam-lean-target:v0.8.1` (also `:latest`): GP 0.8.1, PeerInfo jam_version 0.8.1, fuzzer protocol v1, same JAM_FUZZ / socket conventions as before.
- `ghcr.io/ascrivener/jam-lean-target:v0.8.0`: the previous GP 0.8.0 target.

For Bandersnatch (Draft 35, as GP 0.8.1 cites), the target follows the spec's published vectors where they differ from its prose: Z_pad of 48 octets, and the suite id as the ring transcript label. The Thin signature layout is O ‖ R ‖ s (graypaper#593).



## Comment by @davxy

Can you please open a PR to add the target to https://github.com/jam-conformance/jam-fuzzing/blob/main/scripts/targets.json


## Comment by @ascrivener

Done: #222



## Comment by @davxy

@ascrivener jam-lean image ba49c15f682b (latest) fails minifuzz at the handshake:

```bash
python minifuzz/minifuzz.py -d examples/0.8.1/no_forks --target-sock <sock>
```

Unexpected Fuzzer features enabled by jam lean: 0x00000007
Bit 0x4 is not a defined feature.


## Comment by @ascrivener

Thanks. The target's PeerInfo reply advertised all the features it supports, including 0x4. We had added that bit for a refine extension that never landed in the protocol. The target now replies with the intersection with the fuzzer's features, so it never sets a bit the fuzzer didn't offer. With image `15f6305` (also `latest`), `minifuzz.py -d examples/0.8.1/no_forks` passes 102/102, and so does `forks`.


## Comment by @ascrivener

Update: the jam-lean target has moved from the jam-lean-target repository into jam-lean itself (`target/`), and its image is now `ghcr.io/ascrivener/jam-lean:latest` (also tagged by jam-lean's short commit SHA). Otherwise it is unchanged: same entry point, same `JAM_FUZZ` / `JAM_FUZZ_SPEC` / `JAM_FUZZ_DATA_PATH` / `JAM_FUZZ_SOCK_PATH` packaging, linux/amd64, GP 0.8.1. Each build is checked through the socket with the official 0.8.1 example sessions (forks and no_forks, 102/102 each).

The old name `ghcr.io/ascrivener/jam-lean-target` keeps receiving the same tags for a transition period, so existing setups keep working. #227 switches `targets.json` to the new name. Docs: https://github.com/ascrivener/jam-lean/blob/main/docs/fuzz-target.md



## Comment by @davxy

@ascrivener fuzz spec changed https://github.com/jam-conformance/jam-fuzzing/pull/237


## Comment by @davxy

@ascrivener can we have this working with fuzz spec? https://github.com/jam-conformance/jam-fuzzing/blob/0.8.1-campaign/fuzz-reports/0.8.1/summaries/summary-table.md



## Comment by @ascrivener

Thanks for the heads-up. Both targets now use the fuzz spec as of #237 (1b85472): C = 17, E = 30, Y = 25, R = 5, K = 4, D = 32, L = 24, G_T = 800,000,000, 51 genesis validators, everything else as full. Both images pass the re-recorded 0.8.1 example sessions with minifuzz.py --spec fuzz (forks 102/102, no_forks 102/102):
• jam-lean: ghcr.io/ascrivener/jam-lean:latest (also :34b2616), via ascrivener/jam-lean#394
• jam-rs-verified: ghcr.io/ascrivener/jam-rs-verified:latest (also :e34dbe3), via ascrivener/jam-rs-verified#235

The 💀 results came from our targets still using the pre-#237 fuzz values, so the initial state didn't decode.

Replaying the 13 campaign traces locally, 5 pass fully. In the other 8, every rejection matches, but blocks the fuzzer accepted are rejected because a report's lookup anchor predates the session. jam-lean is meant to follow the GP exactly, so it always runs the GP's ancestor check (§11.4.1, v0.8.1 eq. 11.38), including when feature-ancestry isn't negotiated. With that one check skipped, all 51 steps match, state roots included.
Two requests that would let paper-exact targets pass these:
1. Enable feature-ancestry in campaigns. The README marks it [M1], but the campaign and example sessions offer only fuzz_features = 2 with an empty ancestry list.
2. Send full headers as the ancestry items rather than (slot, hash). The GP check needs the anchor header and its child's prior state root. The last L headers (24 for fuzz) would be enough. If full headers are too heavy, adding the anchor's posterior state root (its child's prior state root) to each (slot, hash) item would also be enough for the check.


## Comment by @ascrivener

One more point on (2): full headers would be better than the extra-field fallback. With headers, a target recomputes each hash and verifies the ancestry itself; with (slot, hash, state root) items it has to trust the fuzzer's state root. Also, the README links the GP 0.7.1 form of this check; v0.8.1 additionally requires the anchor's child header (eq. 11.38: h′_P = H(h), h′_R = x's anchor post-state root), which is why (slot, hash) alone isn't enough.


## Comment by @ascrivener

Opened #241 for the ancestry/anchor-check part, with sessions
