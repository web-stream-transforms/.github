# Web Stream Transforms

Small, composable, zero-dependency `TransformStream` utilities for the [Web Streams API](https://streams.spec.whatwg.org/).

[![CI](https://github.com/web-stream-transforms/web-stream-transforms/actions/workflows/test.yml/badge.svg)](https://github.com/web-stream-transforms/web-stream-transforms/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/web-stream-transforms/web-stream-transforms/blob/main/LICENSE)

## Packages

| Package | npm | Subpaths | Description |
| --- | --- | --- | --- |
| [`@web-stream-transforms/helpers`](https://github.com/web-stream-transforms/web-stream-transforms/tree/main/packages/helpers) | [![npm](https://img.shields.io/npm/v/@web-stream-transforms/helpers)](https://www.npmjs.com/package/@web-stream-transforms/helpers) | `./binary`, `./text` | Generic (`Map`, `Filter`, `Take`, `TakeWhile`, `Drop`, `DropWhile`, `FlatMap`, `Scan`, `Tap`, `Chunk`, `Unique`, `DistinctUntilChanged`, `SlidingWindow`, plus `Partition` for predicate-based two-way splits, `zip` / `concat` for combining multiple inputs, and the terminal functions `toArray` / `forEach` / `reduce` / `some` / `every` / `find` that consume a stream into a promise), binary (`BinaryChunk`, `BinaryTake`, `BinaryDrop`, `BinarySplit`), and text (`TextLine`, `TextSplit`, `TextJoin`) transforms. |
| [`@web-stream-transforms/base-n`](https://github.com/web-stream-transforms/web-stream-transforms/tree/main/packages/base-n) | [![npm](https://img.shields.io/npm/v/@web-stream-transforms/base-n)](https://www.npmjs.com/package/@web-stream-transforms/base-n) | `./hex`, `./base32`, `./base58`, `./base64`, `./base85` | Pluggable `BaseNEncoderStream` / `BaseNDecoderStream` with Base16 (Hex), Base32 (RFC 4648 / Crockford), Base58 / Base58Check, Base64 / Base64URL, and Base85 (Ascii85 / Z85 / RFC 1924 alphabet) codecs. |
| [`@web-stream-transforms/digest`](https://github.com/web-stream-transforms/web-stream-transforms/tree/main/packages/digest) | [![npm](https://img.shields.io/npm/v/@web-stream-transforms/digest)](https://www.npmjs.com/package/@web-stream-transforms/digest) | `./sha256`, `./sha384`, `./sha512`, `./crc32`, `./crc32c`, `./adler32`, `./hmac`, `./verify` | Passthrough `DigestTransformStream` with pluggable algorithms (SHA-256, SHA-384, SHA-512, CRC32, CRC32C, Adler-32) that computes an incremental digest over a byte stream and exposes it as a promise, plus `hmac()` for keyed MACs, `VerifyTransformStream` / `timingSafeEqual` for end-of-stream verification, and `digestStream()` to consume a stream into a digest. |
| [`@web-stream-transforms/crypto`](https://github.com/web-stream-transforms/web-stream-transforms/tree/main/packages/crypto) | [![npm](https://img.shields.io/npm/v/@web-stream-transforms/crypto)](https://www.npmjs.com/package/@web-stream-transforms/crypto) | — | `EncryptTransformStream` / `DecryptTransformStream` for streaming authenticated encryption (AES-GCM with HKDF-SHA-256 per-stream keys, Tink AES-GCM-HKDF streaming AEAD wire format), releasing only verified plaintext segment by segment. |

## Design Principles

- **Zero runtime dependencies**: Built exclusively on standard Web APIs (Web Streams API, and Web Crypto API for Base58Check and streaming encryption).
- **Composable by default**: Standard `TransformStream` subclasses that chain cleanly with `.pipeThrough()` (plus `PartitionStream`, which splits one stream into two outputs instead, `zip` / `concat`, which combine multiple inputs into one output, and terminal functions that consume a stream into a promise).
- **TypeScript-first & tree-shakeable**: Full `.d.ts` declarations, `sideEffects: false`, ESM-native with Node.js 24+ `require()` compatibility.
- **Chunk-boundary safe**: Streaming codecs, line/delimiter splitters, and binary re-chunkers handle arbitrary chunk splits cleanly.

## Quick Example

```ts
import { FilterTransformStream } from "@web-stream-transforms/helpers";
import { TextLineTransformStream } from "@web-stream-transforms/helpers/text";
import { BaseNDecoderStream, base64 } from "@web-stream-transforms/base-n";

// Stream Base64-encoded lines directly from a fetch() response
const payloads = response.body!
  .pipeThrough(new TextDecoderStream())
  .pipeThrough(new TextLineTransformStream({ maxLineLength: 64 * 1024 }))
  .pipeThrough(new FilterTransformStream((line) => line.length > 0))
  .pipeThrough(new BaseNDecoderStream(base64(), { mode: "record" }));
```

## Repository

All packages are developed and tested in the monorepo at [web-stream-transforms/web-stream-transforms](https://github.com/web-stream-transforms/web-stream-transforms).

## License

MIT
