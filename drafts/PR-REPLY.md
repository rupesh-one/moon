# Reply draft for the CHANGES_REQUESTED review on moonrepo/moon#2832

Working copy only. Nothing here has been sent to moonrepo/moon. Post only when Rupesh asks.

## Review-level reply

Thanks for the repro and the grpc-go references. I applied both suggestions in c2dbf8922: the ping interval is 5 minutes and the changelog now says the connection went dead.

I checked the strike mechanics against the source you cited. hyper resets its keepalive clock only on frames it receives, and grpc-go clears ping strikes only when it sends headers or data. During a ByteStream Write bazel-remote sends nothing until it closes the stream, so pings closer than `MinTime` count. My 225 second upload check ended just under the cutoff, so it could not show this. Dead-connection detection is now about 5m20s, and the 20-minute stall stop on our side still covers it.

You are right that a hung handler, or a stalled backend behind a proxy, still acks pings. I left that out of this change.

## Inline replies

- `grpc_remote_storage.rs` interval and comment: Applied as suggested in c2dbf8922.
- `CHANGELOG.md`: Applied as suggested in c2dbf8922.
