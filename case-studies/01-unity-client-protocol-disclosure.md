# 01 — Unity/IL2CPP client: full protocol disclosure and API audit

**Type:** Black-box, Android client + hall API + web API
**Duration:** 14 days
**Status:** Phase 1 partial, engagement complete
**Date:** December 2026
**Disclosure:** Anonymised. Operator, brand, hosts and identifiers removed.

## Summary

A Unity 2020.3.17f1c1 client built on ToLua shipped its entire Lua source unencrypted in a single AssetBundle. That alone yielded the full protocol: 906 operation ids with names, every request and response schema, all route builders, the signing scheme, the error enum, four environment sets, and the dormant GM module.

Server-side, one economy path was repeatable and unvalidated. The write tier was reachable from the public internet but gated on source address, which could not be satisfied from outside the operator's network.

## Findings

| ID | Severity | Title | Status |
|---|---|---|---|
| C-01 | Critical | Reward claim repeatable, fixed credit, no client validation | Proven |
| C-02 | Critical | 15 balance-write operations reachable, gated only by source IP | Identified |
| C-03 | Critical | Entire client Lua shipped unencrypted | Proven |
| C-04 | High | Game RTP values served to the client in cleartext | Proven |
| C-05 | High | Full error-code oracle exposed | Proven |
| C-06 | High | Internal and dev environments served over plain HTTP | Proven |
| H-01 | High | Recharge callback unauthenticated / non-idempotent | Identified, blocked |
| H-02 | High | GM module shipped in release, gated only by a platform check | Proven |
| M-01 | Medium | Operation id selected in the query string, unsigned at that layer | Proven |
| M-02 | Medium | Client writes the player id into a field that carries a day index | Proven |
| M-03 | Medium | Environment and host swap via a writable JSON file on external storage | Proven |
| L-01 | Low | QA flags and partial keys in plaintext metadata | Proven |

## Selected detail

**C-01.** `POST /hallwelfare?ops=211` ×40 followed by `ops=210` credits a fixed 1,753,150 with no server-side validation of any client input. 41 requests per cycle, unlimited repetition, confirmed in the ledger and on two clients. Root cause: payout derived from a config constant, no per-claim or per-player ceiling. Fix: server-side accrual and clamp.

**C-02.** Fifteen write operations named and reachable. All return `INVALIDIP` from a public address while read operations on the same host succeed, so the gate is per-operation and applied after dispatch. They are served on the publisher socket, which speaks TLS with raw protobuf framing and no HTTP layer, so a stock client cannot drive them. Root cause: source address used as an authorisation control. Fix: bind the tier to a session or accept signed calls.

**C-03.** 190 plaintext Lua modules, 906 operations, every schema, all hosts. No instrumentation required — string extraction plus a bundle reader. Fix: encrypt the bundle, strip the GM module.

**C-04.** RTP is returned as `{id, float}` pairs. One game returned 1.075, a positive edge requiring no exploitation. Fix: do not ship the true table.

**M-02.** The day field is field 1 of the sign request; the client writes the player id into field 1 of every body, so all seven daily-sign calls are malformed. Result is `ACTIVITYNOTCONFIGURED` for every day.

## Blockers

The web tier returned 502 from the origin reverse proxy for the entire engagement, closing recharge, order and callback. Combined with the source-address gate, a full write primitive was not reached inside the window.

## Impact

Proven: ~1.75M units per 41 requests at zero cost, unlimited repetition. Unmodified alternative: a 7.5% positive edge on one game. Identified: single-call arbitrary balance write.

## Technique

IL2CPP metadata dump (Il2CppDumper), UnityPy AssetBundle extraction, `protoc --decode_raw`, Frida unpinning, signed replay client, two-client verification.

## Patch priority as delivered

1. Server-side clamp on the claim.
2. Bind or sign the write tier; a source allowlist is not authorisation.
3. Move the operation id into the signed body.
4. TLS on internal and dev, IP-restrict.
5. Encrypt the client bundle, strip GM tooling.
6. Fix the field collision client-side.

## What I'd do differently

Characterise the tier gate on day one instead of the payloads. Four days went into request shapes for operations that were gated on source address anyway, and one read/write comparison would have shown the gate immediately. Route and permission first, body second.
