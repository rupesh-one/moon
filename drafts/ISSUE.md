# Remote cache requests hang for an hour when the server stops responding

A remote cache RPC waits out the one-hour client timeout when the server stops answering and the TCP connection stays open.

`create_clients` sets that timeout:

```rust
.timeout(Duration::from_secs(60 * 60))
```

`connect` enabled `keep_alive_while_idle` and set no `http2_keep_alive_interval`, so tonic never sends an HTTP/2 ping. TCP keepalive was not set. TCP keepalive only catches a peer that stops acknowledging TCP. A peer that keeps acknowledging TCP and stops answering HTTP/2 looks alive for the whole hour.

The request should fail within about a minute. Send a ping every 60 seconds while a request is in flight, and fail it if there is no ack within 20 seconds. Leave idle pings off. The gRPC server default rejects a client ping when there is no active call (`PERMIT_KEEPALIVE_WITHOUT_CALLS` is false), and it rejects pings closer together than 5 minutes while the server is not sending data (`PERMIT_KEEPALIVE_TIME`).
