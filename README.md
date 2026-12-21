# rattle-http

Routing and form decoding for [Rattle](https://github.com/anthropics/rattle) web apps,
on top of [`exo_http_rt`](https://github.com/bigthonk/exograph/tree/main/rattle/rt/crates/exo_http),
a verified HTTP/1.1 server transport (Apache-2.0).

`exo_http_rt` does the HTTP: request parsing proved against RFC 9112 (Content-Length /
Transfer-Encoding conflicts, duplicate lengths, bare CR/LF, header-name syntax, chunked
bodies, caps on line length, header count, head size and body size), response
serialisation, keep-alive, and a thread-per-connection accept loop with connection caps
and timeouts. It leaves "which code answers this request" to the application. This crate
fills in that part:

- **`Routes<T>`**: `(method, pattern)` rows. Segments are literal, `{name}` (one non-empty
  segment, percent-decoded) or `{name:int}` (digits that fit a `u64`). `find` returns
  `Found { target, params }`, `NotFound` (404), or `MethodNotAllowed { allow }` (405 with
  an `allow` value). `HEAD` matches `GET` rows.
- **`Form`**: `application/x-www-form-urlencoded` decoding for query strings and form
  bodies. `+` is a space, `%XX` is decoded, and a malformed escape is refused.

Everything in the crate is pure and `#[total]`: it ends, does not panic, and does no IO.

## Use

```starlark
bazel_dep(name = "rattle_http", version = "0.1.0")
bazel_dep(name = "exo_http_rt", version = "0.1.0")
```

Both resolve through [rattle-registry](https://github.com/papaonlegs/rattle-registry).

```rust
let routes = Routes::new()
    .add("GET", "/health", Page::Health)
    .add("POST", "/api/rounds/{rid:int}/take", Page::Take);

// in exo_http_rt's Handler::admit:
match self.routes.find(head.method.as_str(), head.path()) {
    Matched::Found { target, params } => { /* guard, then Admission::Accept { max_body, .. } */ }
    Matched::NotFound => Admission::Reject(Response::text(404, "Not found.\n")),
    Matched::MethodNotAllowed { allow } =>
        Admission::Reject(Response::text(405, "Method not allowed.\n").header("allow", &allow)),
}
```

[`examples/council_demo`](examples/council_demo/src/main.rt) is a whole server: a route
table, a per-route bearer guard, a JSON POST with a 64 KiB limit, an HTML page, a health
check, and `cache-control: no-store` on every answer.

## Notes for deployments

- `Config::contract` sets no body or write deadline. Set `body_timeout` and
  `write_timeout` on anything reachable from untrusted clients, as the example does.
- Override `Handler::too_large` if 413 answers need your own headers.
- `exo_http_rt` answers a chunk extension (`5;x=y`) and trailer fields with 400. RFC
  9112 says to ignore unknown extensions. Mainstream clients don't send either.

## Licence

MIT. `exo_http_rt` is Apache-2.0.
