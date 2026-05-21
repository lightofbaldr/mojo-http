# mojo-http

> Minimal pure-Mojo HTTP/1.1 server. Raw POSIX sockets via FFI. No external Mojo libraries.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Status: Alpha](https://img.shields.io/badge/Status-Alpha-yellow)](https://github.com/lightofbaldr/mojo-http)

## What this is

A small, self-contained HTTP server written in pure Mojo, contributed to the
Mojo open-source ecosystem as general-purpose web infrastructure.

The goal is the smallest credible HTTP/1.1 server: bind a port, accept
connections, parse the request line, dispatch to a handler, write the
response. No third-party Mojo libraries — `external_call` to libc sockets
is the only dependency.

```mojo
# src/server.mojo — about 200 lines, single file
var sock = socket_create()
socket_bind(sock, make_sockaddr_in(8090))
socket_listen(sock)
while True:
    var client = socket_accept(sock)
    var req = read_request(client)
    var resp = handle_request(req)
    write_all(client, resp)
    socket_close(client)
```

## Why pure Mojo

- **Single-binary deploys.** No Python interpreter, no native-extension
  wheels, no version-pinning hell. Compile once, run anywhere Mojo runs.
- **Predictable latency.** No GIL, no garbage collector pauses.
- **General-purpose.** This server is plain HTTP infrastructure — it doesn't
  dictate what your handlers do.

## Quick start

Requires Mojo 1.0+ (via [pixi](https://pixi.sh)). Tested on **Mojo 1.0.0b2** (May 2026 beta).

```bash
git clone https://github.com/lightofbaldr/mojo-http
cd mojo-http
pixi install                  # pulls Mojo + MAX
pixi run server               # listens on :8090
```

In another terminal:

```bash
$ curl http://localhost:8090/health
{"status":"ok","server":"mojo-http","version":"0.1.0"}

$ curl http://localhost:8090/something-else
{"error":"not found"}
```

Override the port:

```bash
HTTP_PORT=9000 pixi run server
```

## What works today (v0.1.0)

- One connection at a time
- `GET /health` returns a 200 JSON body
- Everything else returns 404
- Request line parsing tolerates leading whitespace and missing version
- Cross-platform: `linux-aarch64` (DGX Spark) + `linux-64` (everything else)

## What's coming (roadmap)

| Version | Feature |
|---|---|
| 0.2.0 | Concurrent connections via `epoll` (Linux) |
| 0.3.0 | Routing helper — declarative path → handler binding |
| 0.4.0 | Streaming response bodies — `Transfer-Encoding: chunked`, SSE |
| 0.5.0 | Request-body parsing — Content-Length + chunked decoding |
| 0.6.0 | TLS via mbedTLS or rustls C bindings |
| 0.7.0 | Benchmark harness vs Python FastAPI, Go net/http, Rust hyper |

## Why this exists

Mojo's ecosystem doesn't yet have a minimal, dependency-free HTTP server. A
pure-Mojo path lets you compile the entire request lifecycle into a single
binary, with no GIL and no garbage-collector pauses in the request path. This
repo is that server and nothing more — generic infrastructure you bring your
own handlers to.

## Contributing

Issues and PRs welcome. Two things we particularly want:

1. **`linux-64` compatibility testing.** Development happens on
   `linux-aarch64` (NVIDIA DGX Spark / GB10). The codebase should be
   cross-platform via `external_call` to libc but real testing on x86 is
   appreciated.
2. **Benchmarks.** We'd love comparisons vs. Python and Go HTTP servers
   under identical request patterns. See the roadmap above for v0.7.0.

## License

Apache-2.0. See [LICENSE](LICENSE).

## Patent notice

This repository is general-purpose HTTP infrastructure, released under
Apache-2.0. It does not implement or describe any separately-maintained
proprietary technology of Light of Baldr LLC.

## Affiliation

Built at [Light of Baldr LLC](https://lightofbaldr.com) (Illinois, USA).
Lead developer: [Adam Kruger](mailto:adam@revelry-inc.com).
