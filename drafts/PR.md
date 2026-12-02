# fix: Fail a remote cache request when the cache stops responding

Fixes the issue described in `ISSUE.md`.

## Problem

`create_clients` gives every remote cache RPC one hour to finish. `connect` turned on `keep_alive_while_idle` without an HTTP/2 ping interval, so no ping was ever sent. A server that stops answering, while its TCP socket stays open, holds the RPC until that hour ends.

## Change

On the tonic endpoint:

```rust
.http2_keep_alive_interval(Duration::from_secs(5 * 60))
.keep_alive_timeout(Duration::from_secs(20))
.keep_alive_while_idle(false)
.tcp_keepalive(Some(Duration::from_secs(60)));
```

A ping goes out every 5 minutes only while a request is in flight. If the ack does not arrive within 20 seconds, the connection fails and the RPC returns. The first failure is about 5m20s after the connection goes dead.

Idle pings stay off. With no active call, the gRPC default is to reject client pings (`PERMIT_KEEPALIVE_WITHOUT_CALLS` is false). While the server is not sending data, pings closer than 5 minutes are also rejected (`PERMIT_KEEPALIVE_TIME`). A server sends no data during a ByteStream upload, so a shorter interval counts as strikes and ends the connection on the third. 5 minutes stays at the limit.

TCP keepalive at 60 seconds covers a peer that stops acknowledging TCP. A peer that still acknowledges TCP needs the HTTP/2 ping.

The changelog entry is under `## Unreleased`.

## Verification

`cargo nextest run -p moon_cache_remote` passed 57 tests. Clippy reports nothing for that crate.

Against a peer that accepts the connection and then stops reading, the 60 second draft failed at about 80 seconds; the 5 minute interval is expected to fail at about 5m20s (not re-run yet). Without the ping, that peer holds the request open.
