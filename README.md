# `warc_archive` — Pure Blood ISO 28500 WARC 1.0 & 1.1 Streaming Parser & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/warc-archive/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/warc-archive/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/warc-archive@v0.1.0 --name warc_archive`
> **Docs & Benchmarks:** [blood-libs.github.io/warc-archive/](https://blood-libs.github.io/warc-archive/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.276 ms | 0.550 ms | **Blood 1.99× faster** |
| WASM32 `Oz` gz | 6.4 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 160.3 KiB / 1876 KiB | 357.2 KiB / 2188 KiB | -55% ELF |
| LLVM Tests | 27/27 passed (1.02s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-copy streaming parser, ISO 28500 validator, payload helper suite, and canonical
writer for **ISO 28500:2009 (WARC 1.0)** and **ISO 28500:2017 (WARC 1.1)** Web ARChive files
(Internet Archive / Common Crawl format) in pure **Blood `v0.0.26`**.

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — works identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation streaming:** `WarcIter`, 56-byte cache-line-sized `WarcRecordRef`, `HeaderIter`,
  `HttpPayloadRef`, `WarcFieldsIter`, and `validate_record_strict` all `@derive(Copy)` and perform
  **0 heap allocations** (verified by `@budget(max_heap_allocs: 0)` tests).
- **SIMD-accelerated scanning:** Uses `std.bytes.find_byte` for line/`:` scanning and length +
  discriminator-byte dispatch with `std.bytes.eq_ignore_ascii_case` for all 30 official & standard
  WARC headers (21 ISO 28500:2017 headers + 9 IIPC / Webrecorder extensions).
- **Canonical writer & builder:** `WarcRecordBuilder`, `write_record`, `write_record_into`, and
  `write_record_ref_into` compute exact `Content-Length`, enforce `\r\n` CRLF framing and trailing
  `\r\n\r\n`, block CR/LF header injection, and round-trip byte-for-byte.

## Installation

Add `warc_archive` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "warc_archive", git: "https://github.com/Blood-Libs/warc-archive", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Copy Streaming Iteration Over a `.warc` Buffer

```blood
let it: warc_archive.WarcIter = warc_archive.WarcIter.new(data)
loop {
    match it.next(data)? {
        .Some(rec) => {
            let kind: warc_archive.RecordTypeKind = rec.warc_type()
            let clen: u64 = rec.content_length()
            let body: [u8] = rec.body_slice(data)
            if kind is .Response {
                let http: warc_archive.HttpPayloadRef = warc_archive.split_http_payload(body)?
                let status: u16 = http.status_code
                let html: [u8] = http.body_bytes(body)
            }
        },
        .None => break,
    }
}
```

### Building & Writing Canonical WARC 1.1 Records

```blood
let rec: warc_archive.WarcRecord = warc_archive.WarcRecordBuilder.warc1_1(
    .Response,
    "<urn:uuid:00000000-0000-4000-8000-000000000002>",
    "2026-10-15T12:00:01.250Z",
)
    .target_uri("https://example.org/index.html")
    .ip_address("93.184.216.34")
    .block_digest("sha1:UZY6V2427646525723")
    .content_type("application/http; msgtype=response")
    .body_str("HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\n<h1>Hello</h1>")
    .build()

let wire: Vec<u8> = warc_archive.write_record(rec)?
```

### Strict ISO 28500 Validation & `application/warc-fields`

```blood
let pair: (warc_archive.WarcRecordRef, u64) = warc_archive.parse_record_ref(wire.view_of())?
warc_archive.validate_record_strict(wire.view_of(), pair.0)?

let fields: Vec<warc_archive.WarcField> = warc_archive.parse_warc_fields(warcinfo_body)?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `WarcError`, `ValidationIssueKind`, `ValidationIssue` |
| `types.blood` | `ByteRange`, `WarcVersion`, all 8 `RecordType`s, `TruncatedReason`, `DigestValue`, profile URIs |
| `header.blood` | All 30 official ISO 28500 & IIPC headers (`HeaderKind`, `WarcHeader`) + O(1) length/byte matcher |
| `parser.blood` | Zero-copy `WarcIter`, 56-byte `WarcRecordRef`, `HeaderIter`, RFC 2822 folding, owned `WarcRecord` |
| `payload.blood` | Zero-copy `split_http_payload` / `HttpHeaderIter` and `application/warc-fields` `WarcFieldsIter` |
| `validate.blood` | Strict ISO 28500:2009 & 2017 validator, `<uri>` / `<urn:uuid:...>` and RFC 3339 date checks |
| `writer.blood` | `WarcRecordBuilder`, `write_record`, `write_record_into`, `write_record_ref_into` |

## Feature Parity vs `jedireza/warc` (`0.4.0`) & ISO 28500

| Feature | `warc_archive` (`v0.1.0`) | `jedireza/warc` (`0.4.0`) | Notes |
|---|---|---|---|
| WARC 1.0 (`ISO 28500:2009`) | Supported | Supported | Strict `\r\n` & `\r\n\r\n` framing + optional lenient mode |
| WARC 1.1 (`ISO 28500:2017`) | Supported | Partial | Full WARC 1.1 headers & fractional-second UTC timestamps |
| All 8 `RecordType`s + `Unknown` | Supported | Supported | Zero-alloc case-insensitive length/byte dispatch |
| Official ISO 28500 headers | 21 + 9 IIPC | 19 | Includes `WARC-Refers-To-Target-URI`, `WARC-Refers-To-Date`, IIPC headers |
| Zero-copy streaming (`0` allocs) | Supported | No | Verified by `@budget(max_heap_allocs: 0)` tests |
| RFC 2822 folded continuation lines | Supported | No | Detection + `unfold_header_value` |
| Multi-value `WARC-Concurrent-To` | Supported | No (`HashMap`) | Preserves header order and duplicates |
| HTTP payload split (`response`/`request`) | Supported | No | Zero-alloc start-line, headers, body split |
| `application/warc-fields` parser | Supported | No | Zero-alloc `WarcFieldsIter` + owned `parse_warc_fields` |
| ISO 28500 semantic validator | Supported | Partial | Full per-type mandatory/prohibited rules + URI/RFC 3339 validation |
| Canonical writer & builder | Supported | Supported | Auto `Content-Length`, anti-CRLF-injection, byte-exact round-trip |
| Freestanding `wasm32-unknown-unknown` | Supported (`0` imports) | No (`uuid`/`getrandom`) | Pure `caps: []`, zero host dependencies |
| GZIP multi-member `.warc.gz` I/O | Out of scope (pure core) | Optional (`gzip` feature) | Decompress chunks externally (e.g. `std.compress`), then pass `[u8]` |
| Direct filesystem `from_path` I/O | Out of scope (`caps: []`) | Supported | Pass mmap/buffered `[u8]` from host layer |

## Verification

```sh
blood check
blood test --engine vm
blood test --engine native
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `warc` 0.4.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`12934120659490033480`), ABBA interleaving, and `5×` liveness gates. Full harness and all 134 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 131-warc-archive Benchmark Workload (ISO 28500 WARC 1.0 & 1.1 Streaming Archive Parse)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.276 ms/call | 0.550 ms/call | **Blood 1.99× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1876 KiB | 2188 KiB | -14% |
| **Native ELF binary** (stripped release) | 160.3 KiB | 357.2 KiB | -55% |
| **Release build time** (cold) | 1.7s | 7.5s | 4.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.345 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 20.9 KiB / **7.3 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.9 KiB / **6.4 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=27 executed=27 passed=27 failed=0 skipped=0 refused=0` (1.02s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.99× faster natively** (`0.276 ms` vs `0.550 ms`) and Blood runs **100% freestanding in WASM32** (`0.345 ms`, `6.4 KiB` `Oz` gz, `0` host imports), whereas `warc` 0.4.0 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -55% native ELF, and -14% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the MIT License (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
Inspired by the ISO 28500:2009 / ISO 28500:2017 standards and [`jedireza/warc`](https://github.com/jedireza/warc)
(Copyright (c) 2016 Reza Akhavan, MIT).
