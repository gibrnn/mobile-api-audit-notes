# Mobile API & Client Reversing — Notes and Case Studies

Black-box work on Android game clients and their backends. Anonymised case studies, methodology, and tooling patterns. Conducted under a signed NDA for the operator. Engagement scope, dates, and client identity cannot be disclosed; all identifying details have been removed or generalised with the client's standing permission to publish methodology and anonymised findings.

## What this covers

- Unity/IL2CPP metadata dumping and AssetBundle extraction
- Lua recovery from ToLua builds, decompilation where needed
- Protobuf and REST schema reconstruction from shipped source
- Frida SSL unpinning, capture setup
- Signed request tooling for replaying arbitrary protocol calls
- Report structure: severity, repro, evidence, impact, patch

## Case studies

| # | Target | Findings | Outcome |
|---|---|---|---|
| 01 | Unity/IL2CPP casino-style client, hall + web API | 12 (10 proven, 3 critical) | Protocol fully mapped, repeatable economy bug proven, write tier characterised |

- [01 — Unity client, full protocol disclosure](case-studies/01-unity-client-protocol-disclosure.md)

## Methodology

[methodology.md](methodology.md) — the sequence I actually run, in order, with what each phase is for and where it usually stops.

## Tooling patterns

[tooling/request-replay.md](tooling/request-replay.md) — building a signed replay client from a recovered protocol.

## Ground rules

Black-box only unless scoped otherwise. No production writes without a designated test account. Everything reproducible from a cold start or it doesn't go in the report.
