---
type: page
url: 'https://github.com/jam-conformance/jam-fuzzing/issues/229'
title: JamVerified
site: github.com/davxy/jam-conformance
created_at: '2026-12-01T19:34:35.000Z'
last_modified: '2026-12-01T19:34:35.000Z'
content_kind: issue
---

# JamVerified

## Issue by @ascrivener

This issue tracks adding jam-rs-verified as a conformance-fuzzing target, alongside jam-lean (#221).

### What it is
[jam-rs-verified](https://github.com/ascrivener/jam-rs-verified) is a Rust implementation of JAM block import (GP **0.8.1**). Its `decode_block` and `import_block` are the functions the repository proves equal to jam-lean (the Lean model of the paper) through Aeneas; the README states exactly what is proved, assumed and trusted. The fuzzer target (`crates/jam-rs-target`) wraps those functions; the wire protocol, state loading, forks and `GetState` are new glue code, not proved. Details: [docs/fuzz-target.md](https://github.com/ascrivener/jam-rs-verified/blob/main/docs/fuzz-target.md).

### Image
- `ghcr.io/ascrivener/jam-rs-verified:latest` (public; every build is also tagged by commit, e.g. `:efdc4aa`), linux/amd64.
- Standard target packaging, no extra command or env: `JAM_FUZZ`, `JAM_FUZZ_SPEC` (`tiny`, `fuzz`, `full`), `JAM_FUZZ_DATA_PATH`, `JAM_FUZZ_SOCK_PATH`. Runs as any uid, binds the socket itself, one fresh session per connection.
- Features: ancestry and fork (the PeerInfo reply is the intersection with the fuzzer's features).
- Each build is checked in CI by running the image as jam-fuzzing runs Docker targets and driving the official 0.8.1 example sessions with minifuzz (forks and no_forks, 102/102 each) before it is pushed.

```
docker run --rm --init --user "$(id -u):$(id -g)" -v /tmp/jam_fuzz:/tmp/jam_fuzz \
  -e JAM_FUZZ=1 -e JAM_FUZZ_SPEC=tiny -e JAM_FUZZ_DATA_PATH=/tmp/jam_fuzz \
  -e JAM_FUZZ_SOCK_PATH=/tmp/jam_fuzz/fuzz.sock ghcr.io/ascrivener/jam-rs-verified:latest
```

### Known limitations
- `Initialize` ancestry items carry (slot, hash) only, so ancestry checks cover headers imported during the session (as in jam-lean's target). The anchor check is not skipped when `feature-ancestry` is off, since that would change the proved import.
- `feature-refine` is not supported.

A PR adding it to `scripts/targets.json` follows. Happy to adjust anything needed for the integration.

