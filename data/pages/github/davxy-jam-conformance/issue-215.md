---
type: page
url: 'https://github.com/jam-conformance/jam-fuzzing/issues/215'
title: '[Spec] Dedicated protocol spec for fuzzing sessions'
site: github.com/davxy/jam-conformance
created_at: '2026-10-20T07:33:36.000Z'
last_modified: '2026-10-20T07:33:36.000Z'
content_kind: issue
---

# [Spec] Dedicated protocol spec for fuzzing sessions

## Issue by @davxy

- `tiny` has only 6 validators. The validator set cannot change size, and disputes can ban only one offender.
- `full` has the real sizes, but its periods are too long for a fuzz run. An epoch is 600 slots, a new validator set takes up to 1200 slots to come into effect, and a forgotten preimage stays for 19,200 slots. Each step is also several times slower.

The `fuzz` dedicated spec keeps a validator set that can change size and makes the periods short. In 3000 slots a run crosses 50 epoch changes, resizes the validator set many times and ejects services.

### Parameters

`fuzz` is `full` with these changes:
| Parameter                            |        `tiny` |        `fuzz` |         `full` |
|--------------------------------------|--------------:|--------------:|---------------:|
| Cores (C)                            |             2 |            85 |            341 |
| Epoch length in slots (E)            |            12 |            60 |            600 |
| Ticket contest length in slots (Y)   |            10 |            50 |            500 |
| Core rotation period in slots (R)    |             4 |             5 |             10 |
| Tickets per block (K)                |             3 |             4 |             16 |
| Preimage expunge period in slots (D) |            32 |           900 |         19,200 |
| Lookup anchor age in slots (L)       |            24 |           600 |         14,400 |
| Block gas limit (G_T)                |    20,000,000 | 4,112,500,000 | 16,450,000,000 |
| Refine gas limit (G_R)               | 1,000,000,000 | 5,875,000,000 | 23,500,000,000 |
| Accumulate gas limit (G_A)           |    10,000,000 |    47,000,000 |     47,000,000 |
| Is-Authorized gas limit (G_I)        |    50,000,000 |   235,000,000 |    235,000,000 |

All the other parameters keep their `full` values. The genesis set has 255 validators (3C). 
Designates can resize it to any size in {6, 9, ..., 255}, as GP 0.8.0 `eq:valcount` allows. 

---

### Implementors actions

- Accept `JAM_FUZZ_SPEC=fuzz` in your target image.
- Comment here when your target supports it, or if a value causes a problem.




## Comment by @emielsebastiaan

@davxy PyJAMaz (`latest` or `v0.3.3-gp0.8.0`) has been updated with support for `JAM_FUZZ_SPEC=fuzz`.


## Comment by @jaymansfield

Don't see any issues with the proposed params.

Added them to JavaJAM 0.4.13.


## Comment by @mikirov

I updated pbnjam as well to include this mode


## Comment by @philoniare

Added the mode to JamForge


## Comment by @davxy

FYI @jam-conformance/implementers 


## Comment by @dakk

Jampy implements this spec


## Comment by @davxy

please review https://github.com/jam-conformance/jam-fuzzing/pull/225 values


## Comment by @daiagi

Jamixir supports `JAM_FUZZ_SPEC=fuzz` from image `ghcr.io/jamixir/jamixir:0.8.0` (GP 0.8.0).


## Comment by @emielsebastiaan

PyJAMaz has `JAM_FUZZ_SPEC=fuzz` support with the updated constants for `GP-0.8.1` in `v0.4.0-gp0.8.1` and `latest`.


## Comment by @daiagi

Jamixir follows the shrunk `fuzz` spec (#237) from image `ghcr.io/jamixir/jamixir:0.8.0-fuzz2` (GP 0.8.0).
