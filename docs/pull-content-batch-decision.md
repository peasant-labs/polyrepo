# Pull content reads: batch transport decision

Status: decision record for `peasant-labs/polyrepo#47`, under the epic
`peasant-labs/polyrepo#46`. The parallel content-read change it builds on
shipped in `peasant-labs/peasant#1334` (default `--concurrency 4`, maximum 8,
no wire change).

## Decision

**Do not declare a batch content transport. No wire-contract change is made,
and the conditional follow-on work (schema operation, Village endpoint,
client adoption behind negotiation) is not created.** The epic closes on this
decision.

Reopen only with production measurements that meet the threshold in
[Threshold](#threshold) — the exact evidence needed is listed under
[What would reopen this](#what-would-reopen-this).

## Threshold

Stated before the results, from the issue's decision rule: a batch transport
is declared only if per-request overhead that batching can actually remove
(round trips and request framing — not per-transcript server work, which
batching must retain) is a **material share of cold-pull wall time at
realistic batch sizes**. Operationally:

- projected wall-time saving **≥ 25%** at the shipped default concurrency (4)
  for a cold pull of **N ≥ 100** transcripts, using **measured** production
  round-trip time and measured per-item server time — not modeled values; and
- the saving must survive the constraints in
  [Constraints if reopened](#constraints-if-reopened).

If the result is close, prefer no new endpoint.

## What was measured

Reproduction (peasant checkout at `fce6468e`, Apple M1 Pro, go1.26.8
darwin/arm64, 2026-12-12; `-race`):

```sh
go test -race ./cmd/peasant/ -run TestVillagePullConcurrencyMeasurement -v -count=3
```

The test (`peasant/cmd/peasant/cmd_village_pull_concurrency_test.go:560`)
runs a synthetic 12-transcript corpus through the production bulk-pull
command against the in-process Village test double, with 60 ms of injected
latency per content GET. Medians over 3 repetitions:

| Mode | Median wall | Content GETs | Peak in flight |
|---|---|---|---|
| `--concurrency 1` (serial) | 2.083 s | 12 | 1 |
| default (flag omitted, 4) | 1.081 s | 12 | 4 |
| `--concurrency 8` (maximum) | 0.959 s | 12 | 8 |

- Default vs serial: **1.93×** wall (48.1% less). Maximum vs serial: 2.17×.
  Maximum vs default: only **11.3%** less — diminishing returns; most of the
  win is already captured at the default.
- Request count is invariant: exactly one content GET per transcript in
  every mode. Bytes are not instrumented by the test; the seeded corpus
  blobs are identical across modes, so bytes are invariant by construction
  in this corpus (hundreds of bytes per blob). Per-mode wall ranges over
  the 3 repetitions: serial 2.070–2.303 s, default 1.028–1.084 s, maximum
  0.947–0.976 s.
- This run differs from the numbers first reported with the parallel-reads
  change (serial 3.487 s, default 1.150 s, maximum 1.042 s, peak 5 at
  maximum): the serial baseline is faster here, so the serial-relative
  speedups are smaller (1.93×/2.17× rather than ~3.0×/3.3×), while the
  maximum-vs-default reduction agrees (9.4% there, 11.3% here). Peak
  in-flight at maximum is timing-dependent (5–8 observed). The test asserts
  schedule invariants, not wall bounds, so neither set of absolute seconds
  is portable.

Failure, cancellation, and equivalence behavior was re-verified at the same
checkout (`go test -race ./cmd/peasant/ -run TestVillagePullConcurrency -v`,
6 pass / 1 skip / 0 fail): serial and parallel schedules agree on totals,
per-transcript statuses, landed hashes, and exit codes on a mixed corpus
(one failure isolated, non-zero exit in both schedules); cancellation stops
scheduling, leaves no partial transcript, and a re-run downloads only what
is missing. The one skip is the terminal-progress subtest, which needs a
Linux pty and is skipped on this macOS host by design; that behavior is
evidenced on Linux CI only.

## What this measurement does not establish

The synthetic test proves the schedule, not production overhead share:

- The 60 ms is an injected sleep in a loopback test double, not a measured
  round-trip time to Village, and the double performs no authorization,
  decryption, or object-store read.
- The corpus blobs are hundreds of bytes each, far below the sizes the
  128 MiB served-blob cap contemplates (no production size distribution was
  measured), so transfer and decryption time are not represented.
- The corpus is N=12 — one listing page, far below the threshold's N≥100 —
  so the waves formula at N≥100 is extrapolated, not measured at scale.
- Injected latency explains only 34.6% (serial), 16.7% (default), and 12.5%
  (maximum) of observed wall. The residual is not decomposed by this test;
  it is predominantly local work (store open, listing, per-item local
  pipeline and writes, race-detector overhead) that a batch endpoint
  cannot remove, and no material part of it is shown to be round-trip
  overhead a batch endpoint could remove.

So the two quantities the threshold needs — production round-trip time and
production per-item server time — remain unmeasured. The sensitivity bound
below shows the decision turns entirely on them.

## Sensitivity: what a batch endpoint could save at most

A batch endpoint must still authorize, read, decrypt, and validate every
transcript (see next section). It can save at most the per-request
round-trip/framing overhead. With N transcripts, client concurrency c,
round-trip overhead RTT, and per-item server work W (authorization +
object read + decrypt + transfer of one transcript, excluding RTT):

```
waves                    = ceil(N/c)
parallel wall (model)    = waves × (RTT + W)
batch wall (model)       ≈ RTT + waves × W   (server keeps c-way parallelism)
max saving % (optimistic) = RTT / (RTT + W)
realistic saving %          = (waves-1) × RTT / (waves × (RTT + W))
```

Optimistic saving % at selected RTT and W (independent of N; the realistic
formula keeps one batch round trip):

| Per-item work W | RTT 20 ms | RTT 50 ms | RTT 100 ms | RTT 200 ms |
|---|---|---|---|---|
| 60 ms | 25.0% | 45.5% | 62.5% | 76.9% |
| 120 ms | 14.3% | 29.4% | 45.5% | 62.5% |
| 250 ms | 7.4% | 16.7% | 28.6% | 44.4% |
| 500 ms | 3.8% | 9.1% | 16.7% | 28.6% |

Reading: optimistic saving ≥25% exactly when W ≤ 3·RTT. With one batch
round trip remaining, the saving at c=4 is `(waves−1)/waves × RTT/(RTT+W)`
— a factor of 24/25 at N=100 — so ≥25% then requires W ≤ 2.84·RTT at N=100
(W ≤ 2.98·RTT at N=1000). The table therefore clears the bar from
W=60 ms/RTT=20 ms (25.0% optimistic, but 24.0% realistic at N=100 — fails)
through W=500 ms/RTT=200 ms (28.6% optimistic, 27.4% realistic — clears),
and fails where RTT is small relative to per-item work. It fails at
loopback/LAN round trips at any tabulated W, and at large W relative to
RTT — plausible once real transcript bytes, object-store reads, and
decryption are included. Two further caveats only lower the saving: a
batch handler that processed items serially on one request would destroy
the client's parallelism and could be slower than parallel GETs; and fixed
per-pull client costs (absent from the model) dilute the percentage,
especially at small N.

Under the issue's rule — measured evidence, and no new endpoint when close —
a modeled bound that clears the bar only under unmeasured assumptions does
not justify a contract change.

## Why batching cannot remove the dominant costs

Verified in the Village pull-content handler
(`village/backend/internal/handler/pull.go:396`; route behind authentication
at `village/backend/internal/router/router.go:285`):

- Per transcript: contract negotiation check (`pull.go:401-403`),
  authorization via `lookupPullable`/`canPullTranscript` — a database fetch
  plus approved-share-group membership probes (`pull.go:45-70`, `:553-568`),
  one object-store GET, one key-unwrap, one authenticated decrypt, one
  identity hash (`village/backend/internal/storage/encrypted.go:140`,
  `:150`, `:154`, `:158-161`), boundary validation, and withheld-owner
  rewriting where applicable (`pull.go:424-452`). Batching amortizes only
  request framing, one authentication pass, and one negotiation check.
- Parallel GETs already overlap round trips: the client attempts HTTP/2
  (`ForceAttemptHTTP2`, `peasant/internal/village/client.go:172`; whether
  the deployed Village front negotiates it was not verified from these
  checkouts), the connection pool caps connections rather than HTTP/2
  streams, and independently of multiplexing the bulk pull sizes the pool
  to `max(5, concurrency)` (`peasant/cmd/peasant/cmd_village_pull.go:63-66`),
  so at the default concurrency of 4 the pool never throttles the workers.
- The skip-gate already batches the currency question in one request and
  removes unchanged transcripts before any content read
  (`schema/pull_skip_gate.go:39-47`); it saves nothing on a cold pull, which
  is exactly the case the sensitivity bound above addresses.
- No batch content operation exists in the contract today; content is
  singular (`schema/openapi/village.go:332`, operation
  `getPullTranscriptContent`). Declaring one is a new wire-contract
  operation: its own schema change and tag before any consumer re-pins,
  plus a streaming Village endpoint and client negotiation with fallback.

## Constraints if reopened

Any future batch design remains bound by:

- **Per-item authorization** with the current pull policy; one item's
  authorization never covers another.
- **No existence or membership oracle**: missing and not-pullable already
  return the identical 404 (`pull.go:559-568`); a batch must withhold
  non-pullable ids by omission, as the skip-gate does, never with per-item
  denied markers.
- **Bounded memory**: the 128 MiB per-transcript cap stays
  (`village/backend/internal/handler/raw_content.go:23`;
  `peasant/internal/defaults/transcript.go:73-84`), and the response must
  stream rather than buffer N blobs (N × 128 MiB in one request is not an
  acceptable bound).
- **No presigned ciphertext URLs**: content crosses only as authenticated
  plaintext after server-side decryption (`pull.go:392-394`).
- Per-item ETag/304 and withheld-owner semantics preserved or explicitly
  redesigned in the contract, and error/cancellation behavior at least as
  good as today's isolated per-transcript failures.
- **Progressive adoption with per-transcript fallback**: the client
  negotiates the batch operation and falls back to the singular
  per-transcript GET (for old servers, omitted ids, and any item the batch
  does not serve); batching is an adoption path, never a replacement.

## What would reopen this

Production measurements, from real client-to-Village traffic, showing all
of:

1. Round-trip time (median and p95) from typical clients to Village.
2. Per-item server time for the pull-content handler, split into
   authorization, object read, decrypt, and transfer — i.e. a measured W.
3. The transcript size distribution and the N distribution for cold bulk
   pulls (the skip-gate already removes unchanged reads on warm pulls).
4. The projected saving at default concurrency 4 and N ≥ 100 meeting the
   ≥ 25% threshold above, computed with the realistic formula
   `(waves−1)·RTT / (waves·(RTT+W))` at median RTT and median W (both
   median and p95 pairings reported; the median pairing governs), fixed
   per-pull client costs in the denominator, and the server preserving at
   least client-side parallelism inside the batch handler.

Until then, `--concurrency` (default 4, maximum 8, serial at 1) is the
supported lever for cold-pull wall time, and it needs no contract change.
