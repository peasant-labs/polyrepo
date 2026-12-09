# Compression on the publish path: prior art and a decision rule

Status: research only. No benchmarks were run. Numbers carry a provenance tag: `[code]` read from
this workspace, `[issue]` project-reported in an issue, `[doc]` vendor documentation, `[src]` vendor
source code, `[estimate]` arithmetic in this document, `[blog]` unverified public claim.

## 0. What this decides

Three separable decisions, not one. Conflating them is the failure mode this document exists to
avoid.

| id | decision | bytes live | settled by |
|----|----------|-----------|------------|
| **T** | compress the publish request body on the wire | only during the request | break-even bandwidth, cap placement, edge behaviour |
| **S** | store the redacted payload compressed | for its lifetime | disk cost vs decompress-on-read and server-side scanning |
| **D** | avoid sending the bytes at all | never | duplication share and distance |

The publish path today: peasant builds a multipart body in a `bytes.Buffer`, sets only
`Content-Type` and `Authorization`, and sends it raw `[code]`. Village wraps the body in a 256 MiB
`MaxBytesReader` and calls `ParseMultipartForm`; a gzip body fails that parse and returns
`400 Invalid multipart form` `[code]`. No schema token advertises request compression; the proposed
name is `request_gzip_v1` `[issue]`. The known corpus has one 35.86 MB session, a 15 s publish
timeout, and a 256 MiB cap applied to decoded bytes `[issue]`.

## 1. Short version

1. **Request-body compression is not the largest lever.** Our publish payload carries `entries[]`
   twice `[issue]`; slimming deletes bytes that no gzip-window codec can recover, and a digest
   pre-flight can delete the entire body when Village already has it.
2. **Every mature system either negotiates or does not send.** LangSmith advertises codecs on
   `/info` `[src]`; gRPC negotiates per call; Git-LFS and OCI omit the upload when the receiver
   already holds the object. Blind sending survives only where the server mandates support (OTLP)
   or answers `415` (Microsoft Graph) — Village answers `400`, the case Graph's design cannot
   recover from `[doc]`.
3. **Gzip pays below roughly 1.15 Gbit/s.** On our reported corpus the break-even is
   1156 Mbit/s `[estimate]`, so at real developer uplinks it should pay — but the ratio rests on a
   single corpus and the edge is unverified.
4. **The strongest reason to build anything is capability, not speed.** At 10 Mbit/s the 35.86 MB
   session takes ~28.7 s raw against a 15 s deadline, so it is unpublishable today; gzip-1 brings it
   to ~9.3 s `[estimate]`.
5. **Recommendation: measure two things first, then build gzip-1 streamed behind a capability
   token.** Cost `entries[]` slimming in parallel; it can moot the transport work.

## 2. What the comparables do

### 2.1 The three named products

**GitHub.** The git protocol never adds a transport coding: packfiles are delta-compressed and
zlib-coded per object, and the real saving comes from haves/wants negotiation, not from compressing
the wire `[doc]`. The REST API documents no request-body coding; the only concrete statement is a
maintainer's note that a coded body is parsed and fails rather than answered with `415` `[src]` — a
third-party diagnosis, not vendor policy. LFS is the clearest topology lesson: a small authenticated
batch POST to the app server, a raw `PUT` to S3, then a verify POST. The app server decides but
never holds the bytes, which is why compression is absent rather than rejected `[doc]`.

**GitLab.** No documented request-body coding on any surface: Workhorse proxies or streams the
multipart body raw; gzip is response-only, and the motive for large uploads is keeping bytes out of
Ruby via direct upload, not sending fewer bytes `[doc]`. Its one request-gzip precedent is the git
client, which sends a coded body un-negotiated for buffered requests over 1 KB and explicitly
disables coding for large streamed requests `[src]`. Its 100 MB limit applies to the proxied body,
the opposite placement from our decoded-byte cap `[doc]`.

**Google Drive.** Resumable upload in 256 KB multiples above a 5 MB simple-upload threshold `[doc]`.
Its compression guidance is receive-side ("set an `Accept-Encoding` header…") with no request-body
guidance `[doc]`. Deduplication claims have no primary source and are excluded `[blog]`.

### 2.2 Design precedents

**Microsoft Graph `CompressionHandler`** is the closest published spec to `#62`. The client gzips
blind, retries uncompressed **only on 415**, "a maximum of one time", never compresses an
already-encoded body or a `Content-Range` request, and must run **before** the retry handler. It
buffers the whole body and keeps both copies for the retry, ~2× peak memory `[doc]` `[src]`. The
decisive line: "Microsoft Graph environments which do not support request body compression yet
return a 400 response code instead of 415" `[doc]` — our exact failure, and the design has no branch
for it.

**LangSmith** ingests via multipart and states: "Per-part `Content-Encoding` is not allowed; the
top-level request may be `Content-Encoding: gzip` or `Content-Encoding: zstd`" `[doc]`. The server
advertises capabilities on `/info`; clients permanently disable multipart on 404 and retry a
streamed body once, buffered, on 422 `[src]`. Since our publish body is already multipart, the same
constraint applies: coding can only be whole-body.

**gRPC and OTLP** take opposite routes. gRPC negotiates `grpc-encoding` per call, advertises
`grpc-accept-encoding`, defaults to identity, and returns `UNIMPLEMENTED` for an unsupported coding
with no automatic fallback `[doc]`. OTLP mandates that servers accept gzip, so clients send blind;
its HTTP spec requires the server to cap the body "including after decompression", recommended
64 MiB `[doc]`.

**Kubernetes** is the negative precedent: KEP-2338 and the merged code are `Accept-Encoding`
response compression only, with a 3 MiB `--max-request-bytes` write cap and no request decompression
`[doc]`. **Elasticsearch** accepts gzip request bodies with no token and caps
`http.max_content_length` at 100 MB, applied to the body *before* compression — a decompressed cap,
enforced mid-inflate with `413` and a connection close `[doc]`.

### 2.3 Structural evidence

**OCI** addresses blobs by the digest of the stored bytes; a cross-repository mount returns `201`
with an empty body, so a mount transfers zero payload bytes, falling back to `202` and a full upload
when unsupported `[doc]`. **Git-LFS** sends only `{oid, size}` in its batch call and the server
omits the upload action entirely when it already has the object `[doc]`. **Hugging Face Xet** is the
chunk-level version of the same idea, with a reproducible content-defined chunking method `[doc]`;
its published dedup ratio is a single anecdote without method and is excluded `[blog]`. **npm** is
the cautionary case: the tarball is embedded base64 in the publish document, a structural +33.3%
tax inherited from CouchDB attachment semantics `[src]`.

### 2.4 Peasant's own competitor set

No direct competitor publishes a whole redacted session to a review collective, but whole-session
uploads exist: Claude Code's opt-in feedback upload, Cursor's shared transcripts, and OpenCode's
public session links until they were discontinued on 2026-10-15 `[doc]`. So consent and redaction
legibility have prior art; the durable publish-transfer contract does not.

The closest structural analogue is trace ingestion. Langfuse batches 512 spans or 5 s with a 4.5 MB
body-parser limit and no request coding `[doc]`. Braintrust splits batches at half a 6 MB request
limit and offers attachments rather than coding the body `[doc]`. Arize Phoenix sends gzip via OTLP
exporter configuration, not a handshake `[doc]`. Pieces never crosses a network `[doc]`.

## 3. Why they compress

- **Bandwidth dominates** (Elasticsearch, LangSmith): pays when bytes ÷ link time exceeds encode
  CPU; stops when the sender is CPU-bound on a fast link.
- **CPU is amortised** (OCI layers, git packfiles): one encode serves many transfers; stops at a
  one-shot body, where the denominator is 1.
- **Duplication at a distance** (git delta, Xet chunks, LFS/OCI digests): pays inside the window or
  against an advertised held set; stops for transformed or distant copies.
- **Content already compressed** (git binary threshold, Graph double-compression guard): pays only
  on high-entropy payloads; our redacted JSON is text, so this motive does not apply.
- **Intermediary constraints** (Drive resumable, S3 multipart): pays when in-flight time or a proxy
  cap dominates byte count; stops for one bounded request.
- **Payload is small** (OTLP 166→168 B, git's 1 KB floor): pays above the floor; stops where
  framing exceeds the gain and the remedy is batching.

## 4. Does our case match

| comparable | motive | verdict | T/S/D |
|---|---|---|---|
| git protocol | already-compressed + delta | different: packfiles arrive uncoded | T negative, D |
| GitHub LFS | digest dedup + topology | different: server never holds bytes | D |
| GitLab | small-payload floor | same at the client, absent on the server | T |
| Drive | intermediary constraints | different: resilience, not fewer bytes | T/D negative |
| Microsoft Graph | bandwidth | same, but its fallback trigger is 415, ours 400 | T |
| Kubernetes / Elasticsearch | cap placement | same: caps on inflated bytes | T, S |
| gRPC / OTLP | bandwidth + floor | same: mandatory coding removes negotiation | T |
| OCI | CPU amortised + CAS | different: immutable digest-addressed layers | D, S |
| S3 | coding is permanent metadata | different: transport and storage collapse | S |
| npm | intra-document duplication | same shape, tax does not transfer | D |
| Hugging Face | CAS across versions | different: ours is intra-document | D |
| agent tools | — | no durable publish contract | none |
| trace ingesters | bandwidth + batching | same: advertised codec, top-level only | T, D |

What does not transfer:

- **Residential uplink.** No comparable publishes a link-speed break-even; every stated threshold is
  in CPU terms. This weakens the argument for T and leaves the break-even to arithmetic.
- **One large JSON body parsed in-process.** Rules out direct-to-storage: a pre-signed upload
  bypasses Village's validation and leaves an unvalidated object stored. It favours cap placement
  we control.
- **A 15 s deadline we control.** A blind-send retry re-uploads the whole body and can consume the
  deadline; this argues for pre-negotiation, or for changing the deadline.
- **An edge we do not control.** Cloudflare → Railway passthrough is unverified; an intermediary
  that buffers or rewrites the coding turns a bandwidth win into a 400.
- **Structural duplication.** Neither Xet nor OCI recovers redundancy inside one document; only a
  long-window codec could, at a memory cost.

## 5. The arithmetic

Break-even, with `S` bytes, link `B`, ratio `r`, encode cost `c` per byte: raw time `S/B`, coded
`S/(r·B) + c·S`. Ignoring fixed cost, `B* = (1 − 1/r)/c`.

gzip-1 on the reported corpus: `r = 3.17`, `c = 488 ms / 103 MB = 4.74 ms/MB`, so
`B* = 0.6845 / 0.004738 ≈ 144.5 MB/s ≈ 1156 Mbit/s` `[issue]` `[estimate]`. gzip-6 and zstd-3
break-evens are unknown because their encode CPU is unmeasured. zstd's 275 MB RSS on a 103 MB body
is 2.67× the corpus and is suspected to be a buffered single-frame artifact; bringing it to ~30 MB
would fix memory feasibility but not the break-even `[issue]` `[estimate]`.

Net seconds saved at gzip-1, `S × 0.6845/B − c·S − 0.050 s` per publish (fixed cost = capability
lookup + framing), all `[estimate]`; bold marks the sign flip:

| payload \ uplink | 1 Mbit/s | 10 Mbit/s | 50 Mbit/s | 100 Mbit/s | 1000 Mbit/s |
|---|---|---|---|---|---|
| 1 MB | +5.42 | +0.49 | +0.055 | **+0.00** | **−0.049** |
| 10 MB | +54.7 | +5.38 | +1.00 | **+0.45** | **−0.043** |
| 35 MB | +191 | +19.0 | +3.62 | **+1.70** | **−0.024** |
| 100 MB † | +547 | +54.2 | +10.4 | +4.95 | **+0.024** |
| 500 MB † | +2736 | +271 | +52.3 | +25.0 | +0.32 |

† above the 256 MiB decoded cap; shown for scale only.

The capability axis matters more than the throughput axis. Within a 15 s deadline:

| | 1 Mbit/s | 10 Mbit/s | 50 Mbit/s | 100 Mbit/s |
|---|---|---|---|---|
| largest body, raw | 1.9 MB | 18.8 MB | 93.8 MB | 188 MB |
| largest body, gzip-1 | 5.9 MB | 58.3 MB | 272 MB | 500 MB |
| 35.86 MB session, raw | 287 s | 28.7 s | 5.7 s | 2.9 s |
| 35.86 MB session, gzip-1 | 90.7 s | 9.3 s | 2.0 s | 1.1 s |

At 10 Mbit/s the known maximum is unpublishable today and comfortably publishable with gzip-1. At
50 Mbit/s the whole known range already fits raw, so the capability win is confined to slow uplinks
— which is precisely the population that needs it.

## 6. The case against

Steelmanned: the payload carries `entries[]` twice `[issue]`, so deleting duplication is strictly
better than shrinking it, and a codec tuned to the unslimmed shape is wasted tuning. The 3.17× is a
point estimate from one corpus with partial methodology; its distribution, the already-compressed
share, and the bytes-weighted benefit are all unmeasured. The edge may not forward the coding at
all. Blind retry cannot work against a 400, and the implementation is 3–5 engineer-days `[issue]`
for a one-shot saving with no reuse denominator.

Adjudicated: true that duplication is structural, that coded bodies 400 today, that all five
decision clauses are currently unknown, and that a blind retry is inoperable. Risks only: small
sessions dominating by count (weighting unmeasured), the edge stripping the coding (unverified), and
cost exceeding value (volume unmeasured). None of the "true" items is an argument against
compression as such; they are arguments against doing it first, blind, or alone.

## 7. Recommendation

Measure first; build no codec yet. Two probes settle the most uncertainty per unit of effort:

1. **Edge passthrough** — one gzip-shaped multipart body through staging Cloudflare → Railway, and
   diff bytes and headers.
2. **Corpus ratio distribution** — gzip-1 over at least 50 stored bodies spanning 1 KB–36 MB,
   reported bytes-weighted with p10/p50/p90.

Gate: the edge passes the body unchanged **and** the bytes-weighted mean is ≥ 2.0× with p10 ≥ 1.1×
**and** the 35.86 MB session clears the 15 s deadline at a shaped 10 Mbit/s with ≥ 2× headroom
(≤ 7.5 s).

If the gate passes, build gzip-1 streamed behind the server-advertised `ContentCapabilities` token
`request_gzip_v1`, with size caps enforced on the inflated stream (`413` and close, as Elasticsearch
and OTLP do) and never a blind send-and-retry. Rollback: withdraw the token; clients send raw. In
parallel, cost `entries[]` slimming (#195); it is the only change that can make the transport work
unnecessary.

Sequencing: slimming decision → capability token + inflated-stream cap placement → streaming encode
→ gzip-1 level swap. Multipart, batching, and a timeout bump all share the same request-body surface;
landing any of them before slimming means re-measuring on a shape that then changes. At-rest
compression is independent and must not ride the same change.

## 8. What this does not measure

| what | corpus | metric | decision threshold |
|---|---|---|---|
| ratio distribution | ≥ 50 stored bodies, 1 KB–36 MB | bytes-weighted mean, p10/p50/p90 | mean < 2.0× reopens the transport question; p10 < 1.1× forces a size floor |
| already-compressed share | same corpus | compressed-embedding byte fraction | > 20% forces per-part or entropy-gated design |
| client CPU + RSS | 103 MB and 35.86 MB bodies | wall, CPU, peak RSS for gzip-1/-6, zstd-3, buffered and streamed | streamed RSS > 2× body or CPU > 10 ms/MB fails the option |
| zstd streaming check | 103 MB body | peak RSS, ratio, window ≤ 8 MB | RSS ≤ 30 MB keeps zstd alive |
| server inflate CPU | 35.86 MB body on Village-class hardware | CPU per raw MB | > 50% of client encode reopens the CPU clause |
| end-to-end publish | 1/10/35 MB synthetic + 3 real bodies | p50/p95/p99 at 1/10/50/100/1000 Mbit/s | p95 at 10 Mbit/s clears 15 s with ≥ 2× headroom |
| count- vs bytes-weighted | one release of publish logs | seconds saved, both weightings | count-win plus bytes-loss forces a floor |
| timeout headroom | 35.86 MB body at shaped 10 Mbit/s | wall vs 15 s | ≤ 7.5 s required |

## 9. Open questions

1. Is a 10–14 s publish on a slow uplink acceptable, or must p95 clear 15 s with headroom — is a
   timeout change a stopgap or the fix?
2. Who owns the hosted edge configuration if it rewrites or strips request headers, and can staging
   probes be approved?
3. What publish volume × size split justifies 3–5 engineer-days — is the goal bandwidth or failed
   publishes?
4. Is `entries[]` slimming in scope before any transport work, given it needs its own schema tag?
5. Is at-rest compression in scope this cycle, or strictly publish latency and structural bytes?
6. If small bodies lose to framing, who sets the size floor?

## Appendix A — dossier index

| dossier | surface | technique | negotiated | maps to us |
|---|---|---|---|---|
| GitHub git protocol | packfiles, haves/wants | delta + zlib | protocol-level | T negative, D |
| GitHub REST/LFS | REST, LFS batch | none / pre-signed S3 | batch `transfers` | D |
| GitLab | Workhorse, git client | response gzip; client gzip ≤ 1 KB buffered | none | T |
| Google Drive | resumable upload | none | none | T/D negative |
| Microsoft Graph | Kiota handler | gzip request body | no token; 415 fallback | T |
| Kubernetes / Elasticsearch | apiserver, bulk API | response-only / gzip request | none | T, S |
| gRPC / OTLP | RPC, OTLP/HTTP | per-call / mandatory | yes / mandated | T |
| OCI | distribution spec | gzip/zstd layers, digest dedup | media type | D, S |
| S3 / tus | object API, resumable | metadata-only coding | tus OPTIONS | S |
| npm | registry PUT | base64 envelope | none | D |
| Hugging Face | LFS + Xet | CAS, chunk dedup | `transfers` | D |
| agent tools | local session logs | none | — | none |
| trace ingesters | ingestion APIs | gzip at top level, batching | `/info` | T, D |

## Appendix B — sources cited

| source | type | supports |
|---|---|---|
| git `remote-curl.c` (master, accessed 2026-12-08) | [src] | 1 KB floor; `use_gzip=0` for large requests |
| opencontainers/distribution-spec v1.1.1 | [doc] | mount `201`, digest identity |
| git-lfs `docs/api/batch.md` | [doc] | omit `actions` when held |
| Microsoft Graph `CompressionHandler.md` | [doc] | 415-only retry, 400 caveat, ordering |
| kiota-http-go `compression_handler.go` | [src] | buffered 2× memory |
| LangSmith "Ingest runs (multipart)" | [doc] | top-level coding only |
| OpenTelemetry OTLP spec | [doc] | mandatory gzip, 64 MiB post-inflate cap |
| OTel exporter spec | [doc] | 64 MiB client max request size |
| Kubernetes KEP-2338 | [doc] | response-only compression |
| Elasticsearch networking settings | [doc] | 100 MB pre-compression cap |
| AWS S3 SigV4 streaming / PutObject | [doc] | `Content-Encoding` as metadata |
| npm `libnpmpublish/publish.js` | [src] | base64 attachment |
| Hugging Face Xet chunking/dedup docs | [doc] | CDC method |
| Google Drive upload + performance docs | [doc] | 256 KB chunks, 5 MB threshold |
| GitLab Workhorse / direct upload docs | [doc] | no request coding |
| Langfuse SDK flush defaults; Braintrust API docs; Phoenix exporter docs; Pieces privacy docs | [doc] | batching, limits, local-only |
| Claude Code, Cursor, OpenCode session-sharing docs | [doc] | whole-session upload precedent |
| `polyrepo#62`, `#63`, `#40`, `schema#195` | [issue] | project numbers, duplication, caps |
| this workspace's publish client and handler | [code] | raw multipart, 256 MiB, 400 |
