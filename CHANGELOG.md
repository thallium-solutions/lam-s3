# @lam/s3 Changelog

All notable changes to `@lam/s3` are documented here.

## [2.6.0] - 2026-12-19

### Changed

- Requires `lamc` 5.0 (`[compatibility] lamc = ">=5.0, <6"`): the compiler
  written in Lammergeier. No API change. The test runner checks the same
  range.

## [2.5.3] - 2026-11-14

### Fixed

- `list(prefix)` and `keys(prefix)` return every object: they read only the
  first `ListObjectsV2` page, so a prefix with more than 1000 objects was
  silently truncated to 1000. They follow continuation tokens now.
- `deleteMany(keys)` deletes more than 1000 keys: S3 accepts at most 1000
  keys per `DeleteObjects` request and refused the whole call
  (`InvalidArgument`); the keys are sent in batches of 1000.

### Tests

- `tests/live_listing_bulk.lam`: 1005 objects written by 15 async tasks are
  all listed and deleted (both fixes; it fails without them), keys with
  spaces, `+`, `%`, `?`, `#`, non-ASCII characters and emoji through
  put/get/stat/list/copy, an empty body, every byte value through `bytes`, a
  presigned PUT made by a plain HTTP client, missing objects, a read past the
  end and a missing bucket.
- `tests/live_backup_composed.lam`: a `BackupJob` class uploading files
  concurrently (small ones with `put`, a large one as a multipart upload
  whose two parts are uploaded by two tasks), verifying sizes, content types
  and SHA-256 digests, restoring with `downloadFile`, moving the manifest, and
  reporting errors through `?` and `do/catch`.
- Both ran against a disposable local SeaweedFS 4.48 with all live tests.

## [2.5.2] - 2026-11-14

### Fixed

- `withCustomerKey(hexKey)` checks that the decoded SSE-C key is 32 bytes
  with `len(bytes(raw))`. It used `len(raw)` on the decoded `str`, which
  counts characters from lamc 4.14 on (strings are sequences of
  characters): a random key whose bytes formed multi-byte UTF-8 sequences
  (most of them) was refused as too short, and a 33-byte key of 32
  characters was accepted. Correct with lamc 4.13 and 4.14.

### Testing

- `offline_customer_key_bytes`: 200 random keys, a key made of UTF-8
  sequences (`c3a9` x 16), high bytes, and 31/33-byte keys; it fails with
  lamc 4.14 without the fix. `offline_composed_v2_pipeline` measures its
  object size with `len(bytes(...))`.

## [2.5.1] - 2026-11-03

### Changed

- Compatible with `lamc` 4.x: `compatibility.lamc = ">=1.18, <5"` (test runner too).

## [2.5.0] - 2026-10-20

### Added

- `S3Config.blockPrivateNetworks`: the client refuses to connect to
  loopback, private, link-local (cloud metadata), CGNAT, reserved and
  IPv6 ULA/link-local/NAT64 addresses, checked on every connection after
  DNS resolution, and ignores environment proxies. For endpoints supplied
  by users. `S3.isPublicAddress(ip)` exposes the check.

### Testing

- `offline_block_private_networks`: literal and named private endpoints are
  refused at connection time, default clients unaffected, address table.

## [2.4.0] - 2026-10-20

### Added

- S3 Object Lock: `createBucketWithObjectLock()`, `objectLockConfig()`
  (`S3ObjectLockConfig`), `setObjectLockDefault(mode, days)`,
  `setRetention(key, mode, untilUnix, bypassGovernance = false,
  versionId = "")`, `retention(key, versionId = "")` (`S3Retention` with
  `isActive(nowUnix)`), `setLegalHold(key, on, versionId = "")` and
  `legalHold(key, versionId = "")`. Refused changes and deletions are
  `S3ObjectLocked` errors; `S3.checkLockMode(mode)` validates modes.
- Versioned buckets: `versions(prefix = "")` (`S3ObjectVersion`, delete
  markers included, all pages) and `deleteVersion(key, versionId,
  bypassGovernance = false)`.

### Testing

- `offline_object_lock_validation` (argument errors and value types);
  `live_object_lock` (Object Lock bucket, default retention, governance
  extend/shorten/bypass, legal hold blocking a bypass, compliance refusals
  and expiry, delete markers, governance removal) passes on SeaweedFS 4.48.

## [2.3.1] - 2026-10-20

### Changed

- Compatible with `lamc` 3.x: `compatibility.lamc = ">=1.18, <4"` (test runner too).

## [2.3.0] - 2026-10-19

### Added

- `uploadPartReader(key, uploadId, partNumber, reader, size)`: uploads a
  multipart part streamed from a native `io.ReadSeeker` (`*os.File`,
  `io.SectionReader`) instead of a buffer in memory; the SDK re-reads it
  from the start on retries. Values that are not an `io.ReadSeeker` give
  `S3TypeError`, a negative size `S3ArgumentError`.
- `uploadPartFile(key, uploadId, partNumber, localPath, offset = 0,
  length = -1)`: uploads a byte range of a local file as one part, streamed
  from disk (`S3FileError` when the file cannot be opened).

### Testing

- `offline_multipart_validation` covers the new argument errors;
  `live_multipart_file` uploads parts from a file range and a section reader
  and checks the object's size and SHA-256.

## [2.2.1] - 2026-10-18

### Changed

- Compatible with `lamc` 2.x: `compatibility.lamc = ">=1.18, <3"` (the test
  runner accepts the same range). Tested with `lamc` 2.0.0; no API change.

## 2.2.0 - 2026-10-24

### Added

- Server-side encryption with customer-provided keys (SSE-C):
  `S3Client.withCustomerKey(hexKey)` returns a client sharing the connection
  whose puts, gets, ranged and streaming reads, stat/exists, multipart
  uploads and copies send the AES-256 key (32 bytes, 64 hex characters).
  Presigned URLs are refused for such clients (they cannot carry the key).
  `hasCustomerKey()`.
- `copyFrom(sourceKey, destKey, sourceCustomerKey = "")`: server-side copy
  where the source is encrypted with another customer key (or none).
- `copyLarge(sourceKey, destKey, size, sourceCustomerKey = "", partSize)`:
  multipart server-side copy (`UploadPartCopy`) for objects above the 5 GiB
  single-copy limit; stores that answer `NotImplemented` (no UploadPartCopy,
  or none with SSE-C, as SeaweedFS) are copied part by part through the
  client instead.

### Testing

- `tests/live_sse_c.lam` (live, `LAM_S3_LIVE_TESTS=1`): round trip with a
  key, reads without the key or with another key refused, ranged and
  streaming reads, multipart upload, copy between keys, large copy with and
  without keys, presign refusal, invalid keys. Verified against SeaweedFS.

## 2.1.0 - 2026-10-15

### Added

- Multipart uploads: `createMultipartUpload`, `uploadPart` (`bytes`, `str` and
  `list[int]` overloads), `listParts` (paginated), `completeMultipartUpload`
  and `abortMultipartUpload`, with `S3Part` values and `S3.maxParts()`.
- Ranged and streaming reads: `getRange`, `getRangeBytes` and
  `open(key, offset, length) -> Result[S3ObjectReader]` with chunked
  `readBytes`/`read`, `close`, and the native `raw` reader for Go interop.
- Bucket helpers `bucketExists`, `createBucket` and `ensureBucket`.
- `put(key, data: bytes)` overload and the explicit `putStream` spelling for
  `any`-typed `io.Reader` values.
- `S3.endpointUrl(endpoint)` and argument validation returning
  `S3ArgumentError` before any network call.
- Live multipart/range test runnable against local S3-compatible endpoints;
  `--live` now runs every `tests/live_*.lam`.

### Fixed

- An explicit `http://` API endpoint is no longer rewritten to `https://`, so
  plain-HTTP gateways such as MinIO and SeaweedFS work. Bare hosts still
  default to HTTPS, and public URLs are still always HTTPS.
- `put(key, list[int])` delegated to the stream overload and always failed with
  "value does not implement io.Reader"; it now uploads the bytes.
- `tests/live_roundtrip.lam` compiles again under Lam 1.18.

### Performance

- `get` and `getRangeBytes` read the response body into one exactly sized
  buffer instead of `io.ReadAll`, which re-grew and re-copied multi-MiB bodies
  many times (about 70% of the CPU of a ranged-read workload).
- `downloadFile` streams to disk instead of buffering the whole object in
  memory.

## 2.0.0 - 2026-09-14

### Changed

- Replaced every `tryX` plus silent fallback pair with one unsuffixed,
  payload-typed `Result[T]` API. SDK, network, filesystem, and configuration
  failures are no longer converted to `false`, empty strings, empty objects, or
  empty collections.
- Replaced direct client construction with `S3Client.connect(...)` overloads
  and made both `connect` and `fromEnv` return `Result[S3Client]`; AWS config
  loading now reports `S3ConfigError` instead of panicking internally.
- Consolidated string, `list[int]`, and native `io.Reader` uploads under
  overloaded `put` methods. Object downloads now use `get -> Result[str]`, and
  key-only listing is exposed as `keys -> Result[list[str]]`.
- Changed `exists` to return non-not-found HEAD failures as `S3HeadError` rather
  than silently treating every SDK error as a missing key.
- Replaced package constructors named `__init__` with `init`, restricted `any`
  to AWS SDK/native interop boundaries, and removed avoidable `go!` fallback
  wrappers while retaining native AWS SDK calls.
- Raised the package major version to 2.0.0 and compiler compatibility to Lam
  `^1.18`.

### Removed

- Removed all 1.x `tryX` methods, boolean/string/list fallback twins,
  type-suffixed `putText`/`putBytes`/`putBuffer`/`putStream` methods,
  `getText`/`getBytes`/`getBuffer`, `listKeys`, and fallback presigned URL
  wrappers. No deprecated aliases remain.

### Testing

- Updated offline coverage for Result-returning factories, failed construction
  without a panic, typed `Result[T]` payloads, overloaded `put` dispatch, inert
  client errors, direct configuration, environment configuration, presigning,
  and deterministic public URLs.
- Added an installed-package offline pipeline composing context, JSON, bytes,
  crypto, connect overloads, presigning, public URLs, and inert client failures.
- Updated the optional live roundtrip source to the 2.x API; it remains strictly
  opt-in and was not used for release verification.

## 2026-09-13

### Changed

- Raised compiler compatibility to Lam 1.16, documented path, Git, and registry
  installation, and added repository metadata plus package test/format scripts.
- Reused `lambytes` for buffer/string conversion while preserving the public S3
  API and AWS SDK boundaries.

### Fixed

- Made the test runner stage cases as a scoped consumer dependency without
  relying on the checkout's parent directories.
- Replaced stale pre-scope package identifiers in current source, tests, and
  notices.

## 2026-09-12

### Changed

- Renamed the canonical library module from its legacy unscoped name to
  `@lam/s3` and updated the manifest, imports, tests, and documentation.
- Updated the test runner to use `lamc` from `PATH`, require a compatible
  compiler before running, and stage the standalone checkout in the scoped
  extlibs layout expected by Lammergeier.
- Updated README paths and commands for the standalone `lam-s3` repository.

### Fixed

- Adjusted the presigned URL regression test to use compiler-supported string
  method syntax.

## 2026-07-11

### Added

- Added standalone Apache-2.0 `LICENSE` and package-specific `NOTICE` files for
  distribution from the external `thallium-solutions/lam-s3` repository.
- Added this package-specific changelog.

### Changed

- Updated package metadata to advertise `Apache-2.0` licensing.

## 2026-07-10

### Added

- Added Result-returning S3 operations for text/bytes object I/O, buffer
  upload/download, stream upload, file upload/download, object stat/head
  metadata, copy, move, key-only listing, bulk delete, config validation, and
  presigned GET/PUT URLs.
- Added direct initialization through `S3Config(...)` and `S3Client.connect(...)`
  for applications that load credentials outside environment variables.
- Added offline coverage for direct configuration, `Result`/`do-catch` config
  handling, presigned URLs, and object defaults.
- Expanded live R2/S3 roundtrip coverage using a dedicated test-object prefix.

### Changed

- Simplified environment configuration to use `S3_BUCKET` instead of separate
  public/private bucket variables.
- Updated AWS SDK for Go v2 pins, including
  `github.com/aws/aws-sdk-go-v2/service/s3 v1.105.0`.
- Expanded README examples for direct configuration, Result-first flows, files,
  buffers, streams, metadata, presigned URLs, and tests.

## 2026-05-09

### Added

- Added offline tests for environment configuration, readiness checks, static
  and client-level public URL generation, URL encoding variants, and
  `S3Object` defaults.
- Added README coverage for configuration, usage, API reference, offline tests,
  and optional live S3-compatible roundtrip testing.

### Changed

- Updated the package test runner to discover every `offline_*.lam` regression
  case automatically.

## 2026-05-07

### Added

- Added the initial S3 package under `third_party/` with S3-compatible
  configuration, object upload/download, listing, deletion, public URL helpers,
  and optional live integration testing.
