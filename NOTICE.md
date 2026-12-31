# NOTICE

`warc_archive` (`Blood-Libs/warc-archive`) is an independent, clean-room pure Blood
implementation of a streaming zero-copy parser, ISO 28500 validator, payload helper
suite, and canonical writer for WARC 1.0 and WARC 1.1 web archive files.

## Upstream Reference & Specifications Studied

- **Rust crate reference:** `warc` `0.4.0` (`jedireza/warc`)
- **Repository:** <https://github.com/jedireza/warc>
- **Commit SHA studied:** `31235a29c7e277577b23648428232326144ecf48`
- **Original Copyright:** Copyright (c) 2016 Reza Akhavan <reza@akhavan.me>
- **Original License:** MIT License
- **International Standards:**
  - ISO 28500:2009 — Information and documentation — WARC file format (WARC 1.0)
  - ISO 28500:2017 — Information and documentation — WARC file format (WARC 1.1)
  - RFC 2822 / RFC 5322 — Internet Message Format (folded header continuation lines)
  - RFC 3339 — Date and Time on the Internet: Timestamps

This repository contains no code copied verbatim from `jedireza/warc`; all Blood source
files are original implementations written to conform to ISO 28500 (WARC 1.0 & 1.1) and
are licensed under the MIT License (see `LICENSE`).
