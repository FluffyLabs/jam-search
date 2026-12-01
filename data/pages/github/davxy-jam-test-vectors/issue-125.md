---
type: page
url: 'https://github.com/jam-conformance/jam-test-vectors/issues/125'
title: 'Tiny chainspec: list G_A, G_I, W_A and the ring size in the README'
site: github.com/davxy/jam-test-vectors
created_at: '2026-11-30T11:57:03.000Z'
last_modified: '2026-11-30T11:57:03.000Z'
content_kind: issue
---

# Tiny chainspec: list G_A, G_I, W_A and the ring size in the README

## Issue by @ascrivener

Two questions on the v0.8.1 vectors (#117):

1. **Tiny chainspec gas and size limits.** The CHANGELOG (#587) says "The tiny values do not change", and the tiny vectors behave as if G_A = 10,000,000 and G_I = 50,000,000 (e.g. reports tiny `too_high_auth_gas-1` at 50,000,001, `too_high_work_report_gas-1`, and the accumulation round split in `service_reads_transfers_before_work_digests-1`). But the README's tiny chainspec doesn't list G_A or G_I. Could the README list them, and W_A too? v0.8.1 (#557) raised full W_A to 196,608: is tiny's 64,000 or 196,608? No vector currently depends on it.

2. **Ring size for tiny.** `stf/safrole/README.md` says ring_size = 6 for tiny, i.e. a 512-point domain. Could the top-level README's tiny chainspec say this too, since it decides the ring root (gamma_Z)?

