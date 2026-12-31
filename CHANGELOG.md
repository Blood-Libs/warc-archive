# Changelog

All notable changes to `warc_archive` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core types & error taxonomy (`error.blood`, `types.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `WarcError`, `ValidationIssueKind`, `ValidationSeverity`,
    and `ValidationIssue`.
  - `ByteRange`, `WarcVersion` / `WarcVersionKind` (`1.0`, `1.1`, `Other`), all 8 ISO 28500
    `RecordType` / `RecordTypeKind` variants (`warcinfo`, `response`, `resource`, `request`,
    `metadata`, `revisit`, `conversion`, `continuation`) plus `Unknown`, `TruncatedReason`,
    `DigestValue` / `DigestValueRef`, and standard revisit profile URI constants.
- **Official & standard headers (`header.blood`):**
  - All 21 official ISO 28500:2009 & ISO 28500:2017 headers plus 9 standard IIPC / archive
    ecosystem headers (30 named headers total) and `Unknown(str)`.
  - Zero-allocation case-insensitive `parse_header_kind` switching by length and discriminator byte
    with SIMD-accelerated `std.bytes.eq_ignore_ascii_case`.
- **Zero-copy streaming parser (`parser.blood`):**
  - `@derive(Copy)` `WarcIter`, 56-byte cache-line-sized `WarcRecordRef`, `HeaderIter`, and
    `HeaderRef` with SIMD `std.bytes.find_byte` line/colon scanning, RFC 2822 folded continuation
    header support, `unfold_header_value`, strict `\r\n` / `\r\n\r\n` validation, anti-DoS header
    count/byte limits, and ergonomic owned `WarcRecord` conversion.
- **Payload helpers (`payload.blood`):**
  - Zero-copy `split_http_payload`, `HttpPayloadRef`, `HttpHeaderIter`, and `find_http_header` for
    HTTP `response` and `request` records.
  - Zero-copy `WarcFieldsIter` and owned `parse_warc_fields` for `application/warc-fields`
    (`warcinfo` and `metadata` records).
- **ISO 28500 validator (`validate.blood`):**
  - Zero-allocation `is_valid_warc_uri`, `is_valid_urn_uuid`, `is_valid_rfc3339`,
    `is_valid_warc_date` (WARC 1.0 vs WARC 1.1 fractional seconds), `validate_record_strict`, and
    comprehensive diagnostic `validate_record`.
- **Canonical writer & builder (`writer.blood`):**
  - Fluent `WarcRecordBuilder`, `write_record`, `write_record_into`, `write_records_into`, and
    zero-parse `write_record_ref_into` with automatic `Content-Length` calculation and CR/LF
    injection rejection.
- **Verification suite:**
  - 27 tests across `parser_tests.blood`, `validate_payload_tests.blood`, and `property_tests.blood`,
    including `@budget(max_heap_allocs: 0)` proofs, exhaustive truncated-prefix tests, and `std.Tape`
    round-trip and zero-trap fuzzing.
