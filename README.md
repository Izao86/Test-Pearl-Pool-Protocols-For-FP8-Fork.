# RabbitMiner — PRL FP8 Mining Protocols

**Miner integration specification · December 2026**

RabbitMiner provides two TCP mining interfaces for Pearl (PRL). The JSON interface preserves the existing message format while extending it for FP8. The Pearl Gateway interface follows the upstream Stratum pool-mode protocol, with a RabbitMiner-specific FP8 extension.

This document describes the client-facing wire protocol, not an official Pearl or JSON standard. FP8 interoperability with third-party miners is experimental. Example identifiers and proofs enclosed in angle brackets are placeholders, not valid test vectors.

## 1. Connection overview

| Feature | JSON | Pearl Gateway |
|---|---|---|
| Testnet2 port | 11902 | 11922 |
| Transport | TCP / JSON | TCP / JSON |
| Parameters | Named JSON object | Positional JSON array |
| Authorization | `mining.authorize` | `mining.subscribe`, then `mining.authorize` |
| Share target | 32-byte big-endian hex | Compact nBits (JSON integer) |
| FP8 submission | Base64 PlainProofV4 | Hex Certificate V4 |
| ZK proving | Pool | Miner |
| GZIP | Negotiated | Not supported |
| FP8 selection | Job certificate version | `fp8-v4` capability and job certificate version |

Confirm the public hostname and port availability with the pool operator. Testnet2 is a benchmark network; no payouts are made. Miner identifiers may contain 1–128 ASCII letters, digits, underscores or hyphens. A worker can be appended as `miner.worker`. Miner identifiers are normalized to lowercase.

Send one JSON object per LF-terminated frame. Accumulate TCP data until a complete frame is available. Requests contain `id`, `method` and `params`; responses echo the request ID. Server notifications use `id: null`. JSON-RPC batches are not supported. These interfaces use plain TCP, not HTTP, WebSocket or gRPC.

## 2. Common FP8 requirements

The job's certificate version selects the proof format: versions 1–3 use the corresponding legacy PoW, while version 4 uses FP8. Do not select the algorithm by port or network name alone. On a version change, switch proof formats and discard obsolete work. Retain the job ID, header, target and ancestor window together for each submission.

Use the upstream FP8 algorithms and serialization from [Pearl PR #528 — FP8 consensus hardfork](https://github.com/pearl-research-labs/pearl/pull/528). Testnet2 activation height is 150283. Use the exact Pearl revision supported by the pool for binary proof compatibility.

### Incomplete block header

The incomplete header is 76 bytes:

| Offset | Bytes | Field | Encoding |
|---:|---:|---|---|
| 0 | 4 | Version | uint32 LE |
| 4 | 32 | Previous block hash | Reverse of display-order hash |
| 36 | 32 | Merkle root | Reverse of display-order hash |
| 68 | 4 | Timestamp | uint32 LE, Unix seconds |
| 72 | 4 | Network nBits | uint32 LE |

The full header is 108 bytes: the incomplete header followed by the 32-byte proof commitment. Do not append a Bitcoin nonce or replace network nBits with the share target.

### Ancestor window

A V4 job includes 1–4 complete ancestor headers, each encoded as 216 hex characters, ordered from nearest to oldest. The first header corresponds to the job's previous block hash. Each subsequent header must match the preceding header's previous block hash. Preserve the supplied raw header bytes.

For Certificate V4, the selected ancestor is the first 108 bytes of the public data. The certificate also carries the 0–3 intermediate headers preceding that ancestor in the advertised window. Follow the FP8 rules in [PR #528](https://github.com/pearl-research-labs/pearl/pull/528/files).

### Difficulty

Always use the share target associated with the submitted job. Network nBits remains unchanged in the header. JSON provides the expanded target directly. Gateway provides positive compact nBits `b`: exponent `e = b >> 24`, mantissa `m = b & 0x007fffff`. The expanded target is `m × 256^(e−3)` (right shift for `e < 3`). Apply the upstream FP8 geometry scaling, quantization and jackpot policy rather than treating the raw target as the final jackpot threshold.

## 3. JSON — port 11902

### 3.1. Authorize

Client:

```json
{"id":1,"method":"mining.authorize","params":{"wallet":"benchmark_01","worker":"RTX5090","agent":"ExampleMiner/1.0","password":"x","type":"v2"}}
```

| Field | Description |
|---|---|
| `wallet` | Required miner identifier; may include `.worker` suffix |
| `worker` | Optional explicit worker name; overrides the suffix |
| `agent` | Recommended client identifier |
| `password` | Optional; not used for Akoya authentication or difficulty |
| `type` | Optional `v2` requests GZIP proof compression |

An initial difficulty can be requested with `wallet: "benchmark_01=1000000000000.RTX5090"`. The pool may adjust it. Do not send `mining.subscribe` on this interface.

Server (GZIP accepted):

```json
{"id":1,"result":true,"error":null,"type":"v2"}
```

Without compression, omit `type` from the request; the response also omits it. Enable GZIP only after receiving the top-level `type: "v2"` acknowledgement. This field selects compression, not the PoW version.

### 3.2. Receive work

Server:

```json
{"id":null,"method":"mining.notify","params":{"job_id":"<job-id>","header":"<152 hex chars>","target":"000000000000ffff000000000000000000000000000000000000000000000000","height":159603,"cert_version":4,"ancestor_headers":["<216 hex chars>"]},"error":null}
```

| Field | Description |
|---|---|
| `job_id` | Opaque job identifier |
| `header` | 76-byte incomplete header, hex; includes personalized Merkle root |
| `target` | 32-byte big-endian share target, hex |
| `height` | Height of the block being mined |
| `cert_version` | Required certificate version |
| `ancestor_headers` | V4 only; ancestor window defined in Section 2 |

The example target corresponds to compact `0x1b00ffff`. No separate `mining.set_difficulty` message is sent; target changes arrive in new jobs. For V1–V3, `ancestor_headers` is absent.

### 3.3. Submit a share

Client:

```json
{"id":2,"method":"mining.submit","params":{"job_id":"<job-id>","plain_proof":"<standard base64>","cert_version":4}}
```

`job_id` and `plain_proof` are required. `cert_version` is optional; when nonzero it must match the job. Optional numeric `hs` does not determine credited work or pool-side hashrate.

For FP8, serialize the upstream `PlainProofV4` using fixed-width bincode encoding, without trailing bytes. Refer to [PR #528](https://github.com/pearl-research-labs/pearl/pull/528/files) and the [official V4 PoW implementation](https://github.com/pearl-research-labs/pearl/tree/master/zk-pow/src/v4). The legacy INT8 PlainProof is not interchangeable with PlainProofV4.

- Raw mode: `base64(serialized_plain_proof)`.
- GZIP mode: `base64(gzip(serialized_plain_proof))`.

Use standard RFC 4648 Base64 with padding as required, not Base64URL. Only the proof is compressed; the JSON frame remains uncompressed. Once GZIP is negotiated, send compressed proofs exclusively. Maximum decoded proof size is 6 MiB; maximum JSON frame size is 8 MiB, including Base64 and JSON overhead.

Server (accepted):

```json
{"id":2,"result":true,"error":null}
```

Server (rejected):

```json
{"id":2,"error":{"code":21,"msg":"stale network job"}}
```

The pool generates the ZK certificate for a network-target candidate. Ordinary shares do not require client-side ZK proving.

## 4. Pearl Gateway — port 11922

The baseline protocol is defined by [Pearl PR #536 — Stratum pool mode](https://github.com/pearl-research-labs/pearl/pull/536). The V4 capability and ancestor-window extension below are RabbitMiner-specific and are not claimed to be an upstream FP8 standard.

### 4.1. Subscribe and authorize

Client:

```json
{"id":1,"method":"mining.subscribe","params":["ExampleMiner/1.0",null,"fp8-v4"]}
```

The third parameter must be the case-sensitive string `fp8-v4` to receive V4 jobs. Session resumption is not supported.

Server:

```json
{"id":1,"result":[[["mining.set_difficulty","<session-id>"],["mining.notify","<session-id>"]],"0701020304050607",0],"error":null}
```

The second result element is the session's 8-byte `extranonce1` in hex. The third is `extranonce2_size`, always zero. Keep extranonce1 unchanged throughout the session and use an empty extranonce2.

Client:

```json
{"id":2,"method":"mining.authorize","params":["benchmark_01.RTX5090","x"]}
```

An optional password such as `d=1000000000000` requests initial difficulty. The login submitted later must exactly match the authorized login, including case.

Server:

```json
{"id":2,"result":true,"error":null}
```

### 4.2. Receive work

The server sends the compact share target before the corresponding job:

```json
{"id":null,"method":"mining.set_difficulty","params":[453050367]}
```

Here `453050367` is `0x1b00ffff`, not a Bitcoin difficulty multiplier.

```json
{"id":null,"method":"mining.notify","params":["<job-id>","<prevhash>","<coinb1>","<coinb2>",["<merkle-branch-hash>"],"20000000","1b00c9db","69ef0000",true,4,["<ancestor-header>"]]}
```

| Index | Field | Encoding |
|---:|---|---|
| 0 | `job_id` | String |
| 1 | `prevhash` | 32-byte display-order hash, hex |
| 2 | `coinb1` | Non-witness coinbase prefix, hex |
| 3 | `coinb2` | Non-witness coinbase suffix, hex |
| 4 | `merkle_branch` | Array of display-order hashes, hex |
| 5 | `version` | 8-character numeric hex |
| 6 | `nbits` | Network compact target, 8-character numeric hex |
| 7 | `ntime` | Unix timestamp, 8-character numeric hex |
| 8 | `clean_jobs` | Boolean |
| 9 | `cert_version` | Integer 1–4 |
| 10 | `ancestor_headers` | V4 only; ancestor window |

Legacy jobs have 10 elements; FP8 jobs have 11. Do not apply Bitcoin Stratum word-swapping or roll `ntime`. Stop obsolete work when a new clean job arrives.

### 4.3. Construct the header

1. Decode `coinb1 + extranonce1 + coinb2` as hex to obtain the non-witness coinbase.
2. Compute its raw double-SHA256 digest (`SHA256d`).
3. For each Merkle branch entry, decode and reverse the display-order hash; compute `SHA256d(current_root || sibling)`.
4. Construct the 76-byte header as specified in Section 2, using the resulting raw Merkle root directly, and reversing `prevhash` from display order. Encode version, timestamp and network nBits as little-endian uint32 values.

Refer to the baseline Gateway protocol in [PR #536](https://github.com/pearl-research-labs/pearl/pull/536/files).

### 4.4. Certificate V4

The client must generate a complete ZK certificate for every Gateway share. Use the upstream FP8 prover and the assigned share target, keeping network nBits unchanged in the header.

| Field | Bytes | Encoding |
|---|---:|---|
| Certificate version | 4 | uint32 LE = 4 |
| Block hash | 32 | Raw SHA256d digest |
| Public data length | 4 | uint32 LE, 1–832 |
| Public data | Variable | Upstream V4 public statement, beginning with the selected 108-byte ancestor |
| Proof data length | 4 | uint32 LE, 1–62000 |
| Proof data | Variable | Upstream V4 ZK proof |
| Intermediate ancestor count | 1 | CompactSize, 0–3 |
| Intermediate headers | 108 × count | Raw full headers, prefix of the advertised window |

Hash binding:

- `proof_commitment = SHA256d(uint32LE(4) || public_data)`
- `full_header = incomplete_header || proof_commitment`
- `block_hash = SHA256d(full_header)`

Here `||` denotes byte concatenation. Serialize the block hash as a raw digest, not a reversed display hash. The selected ancestor and intermediate headers must match the job's advertised window. No trailing bytes are permitted.

For the proof construction and public statement, use [PR #528](https://github.com/pearl-research-labs/pearl/pull/528/files). This document specifies the certificate envelope, not the internal cryptographic proof layout.

### 4.5. Submit a share

Client:

```json
{"id":3,"method":"mining.submit","params":["benchmark_01.RTX5090","<job-id>","","69ef0000","<certificate-hex>"]}
```

Exactly five strings: original login, job ID, empty extranonce2, original ntime, and the complete serialized certificate in hex without a `0x` prefix. Do not submit a PlainProof, bare ZK proof or full block.

Server (accepted):

```json
{"id":3,"result":true,"error":null}
```

Server (rejected):

```json
{"id":3,"result":null,"error":[23,"below share target",null]}
```

Maximum JSON frame size: 300 KiB. Maximum certificate hex length: 256 KiB (128 KiB decoded); V4 field limits also apply. No GZIP compression is supported.

## 5. Error handling and job lifecycle

| Code | Meaning | Client action |
|---:|---|---|
| 20 | Invalid request/proof format, unsupported method or verifier busy | Check format; back off on busy |
| 21 | Unknown or stale job | Switch to current work |
| 22 | Duplicate share / deduplication rejection | Do not resubmit processed work |
| 23 | Invalid proof or insufficient difficulty | Check proof, header, certificate version and target |
| 24 | Not authorized or invalid login | Reauthorize or reconnect |

Error messages are illustrative and may vary. A successful submit response acknowledges the share, not network acceptance of a block or guaranteed credit. There is no separate block-acceptance notification in these interfaces.

Keep outstanding submissions bounded. Do not retry stale or duplicate work indefinitely. Reconnect and repeat authorization after a disconnect. Gateway clients without the V4 capability must reconnect with a compatible implementation after activation. Unlisted heartbeat or configuration methods are not supported.

## 6. Official upstream references

- [Pearl PR #528 — FP8 consensus hardfork](https://github.com/pearl-research-labs/pearl/pull/528): Certificate V4, FP8 verification and activation rules.
- [Pearl PR #536 — Stratum pool mode for pearl-gateway](https://github.com/pearl-research-labs/pearl/pull/536): positional Stratum transport and miner-side ZK proving.
- [Pearl FP8 proof implementation](https://github.com/pearl-research-labs/pearl/tree/master/zk-pow/src/v4): upstream proof types and cryptographic algorithms. The `master` link is for navigation; use the exact compatible revision for integration.

Before deploying a miner, confirm the supported upstream revision and test real FP8 shares, difficulty changes, stale jobs and network-target candidates on Testnet2. Neither the examples nor this specification alone establish successful interoperability.
