# [bug] Remote cache requests hang for an hour when the server stops responding

**Describe the bug**

A remote cache RPC waits out the one-hour client timeout when the server stops answering and the TCP connection stays open.

`create_clients` sets that timeout on the service shared by the Action Cache, CAS, ByteStream, and Capabilities clients:

```rust
.timeout(Duration::from_secs(60 * 60))
```

`connect` enables `keep_alive_while_idle` and sets no `http2_keep_alive_interval`, so tonic never sends an HTTP/2 ping. TCP keepalive only catches a peer that stops acknowledging TCP. A peer that keeps acknowledging TCP and stops answering HTTP/2 looks alive for the whole hour.

A cache error already fails open: a manifest lookup becomes a miss, and a failed blob download leaves the task to rerun. A hang never becomes that error.

**Steps to reproduce**

1. Run bazel-remote 2.6.2 behind a TCP proxy that accepts the connection, forwards the first 16 MiB, then stops forwarding while leaving both sockets open.
2. Run moon 2.5.6 (the same client code is on master, 2.6.8) with that endpoint as the remote cache, on a task whose output is already stored.
3. The run prints `Hydrating cache manifest` and stays there. Killing it after 5 minutes still shows the download in progress.

**Expected behavior**

The read fails within about a minute, and the task reruns. Send an HTTP/2 ping every 60 seconds while a request is in flight, and fail the request if there is no ack within 20 seconds. Leave idle pings off. The gRPC server default rejects a client ping when there is no active call (`PERMIT_KEEPALIVE_WITHOUT_CALLS` is false), and it rejects pings closer together than 5 minutes while the server is not sending data (`PERMIT_KEEPALIVE_TIME`).

**Environment**

- Moon 2.5.6, reproduced. Master at 2.6.8 has the same client code (`crates/cache-remote/src/grpc_remote_storage.rs`).
- Remote cache: bazel-remote 2.6.2.

**Additional context**

With the ping interval and ack timeout above, the same proxy repro ends the download at about 80 seconds with `KeepAliveTimedOut`. The task reruns and passes. A 32 MiB upload throttled to 150 KB/s (about 225 seconds) still completes, with no `GOAWAY` or `too_many_pings`. bazel-remote sets no keepalive policy, so the grpc-go defaults apply.
