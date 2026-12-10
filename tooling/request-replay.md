# Building a signed replay client

Pattern for turning a recovered protocol into a tool. No client code included, since the signing scheme is operator-specific.

1. Recover the parameter order and the signing routine from the client. In ToLua builds this is a small Lua function; the key is a 32-char hex literal near it.
2. Hash over sorted `key=value` pairs with non-alphanumerics stripped, uppercased, secret appended. Timestamp goes in the signed set, so requests expire.
3. Send the body as a raw protobuf buffer, `application/octet-stream`. Never form-encode it.
4. One connection per call, 20s timeout. Sequential with a short sleep — most backends hold a per-operation lock for a second or two and will return a lock code on parallel repeats.
5. Print the response body as hex and decode with `protoc --decode_raw`. Field 1 is almost always the result code; read the enum, not the text.
6. Mode per body shape, so a body is one flag rather than a rewrite.
7. Verify every write on a second client after a relog.
