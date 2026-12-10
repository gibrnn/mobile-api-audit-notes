# Methodology

Order matters more than tools. Each phase exists to make the next one cheaper, and most engagements stop at one of them.

1. **Static first, always.** Extract the client before touching the network. IL2CPP metadata dump, AssetBundle enumeration, Lua recovery. The protocol vocabulary usually falls out of this in an hour, which makes every later request a known call rather than a guess.
2. **Map routes before bodies.** Route builders and per-op URL constructors are in the client. Getting the route wrong produces a handler-not-found code that looks like a wall and isn't.
3. **Build the code map early.** The client's own error enum turns the API into a readable oracle: parameter errors, lock errors, permission errors and auth errors all become distinguishable in one pass instead of five.
4. **Separate the tiers.** Client-callable, server-callable and admin-callable operations are usually distinguishable by name prefix, by route, and by the error the server returns. Characterise the gate — route, role, or source address — before spending time on bodies.
5. **Find the parameter-trust bugs.** Enumerate every request message carrying an amount, count, rate or id. Those are the credit primitives. A claim path that trusts a client-supplied number with no server-side clamp is the finding.
6. **Prove on two clients.** Write, relog, read from a second device. A change visible only in the session that made it is not evidence.
7. **Write while testing.** A running log of attempt and result per line. The report is assembled from it, not remembered.

Where it stops: an operation gated on a source address cannot be reached from outside the allowlist, and a binary framing layer cannot be driven by an HTTP client. Both are worth documenting as blockers with a reproduction of the block.
