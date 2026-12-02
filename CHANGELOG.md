# Changelog

Notable changes to Mira, in the format of
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioned by
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Being pre-1.0, anything here may change: the block format, the query document,
the config keys, the `/mcp` tool set.

## [Unreleased]

## [0.4.6] - 2026-12-02

### Changed

- **Dependency bumps, landed as one.** arrow 60.1.0 → 60.2.0, prost and
  prost-build 0.14.4 → 0.14.6, hyper 1.12.0 → 1.13.0, clap 4.6.7 → 4.6.10,
  clap_complete 4.6.11 → 4.6.12, bytes 1.12.1 → 1.12.2, crc32fast 1.5.3 →
  1.5.6, flate2 1.1.10 → 1.1.11, regex 1.13.1 → 1.13.2, yaml-rust2 0.13.0 →
  0.13.2; svelte 5.59.2, vite 8.4.0 and vite-plugin-svelte 7.3.2 in the UI,
  whose bundle is rebuilt to match; @changesets/cli 3.1.0, markdownlint-cli2
  0.24.2, mkdocs-material 9.8.1 and the pinned action SHAs. Nothing in the
  on-disk format or the query surface moves.

### Security

- **RUSTSEC-2026-0543 (chrono unmaintained) is ignored in `deny.toml`.** It is
  an unmaintained notice, not a vulnerability, with no fixed version; chrono is
  a hard dependency of arrow-array and Mira never calls it.

## [0.4.5] - 2026-11-03

### Changed

- **Dependency bumps, landed as one.** arrow 60.0.0 → 60.1.0, tonic and
  friends 0.14.6 → 0.14.9, tokio 1.53.3 → 1.54.1, libc 0.2.190 → 0.2.191,
  memmap2 0.9.11 → 0.9.12, crc32fast 1.5.2 → 1.5.3; svelte 5.57.3 and
  vite 8.3.5 in the UI, whose bundle is rebuilt to match; mkdocs-material
  9.8.0 and the pinned action SHAs. Nothing in the on-disk format or the query
  surface moves.

### Security

- **zstd 0.14.3, zstd-safe 8.2.0, zstd-sys 2.1.2** for RUSTSEC-2026-0391,
  -0398, -0403 and -0410; **rustls-webpki 0.103.16** and **webpki-roots
  1.0.11** for RUSTSEC-2026-0382 and -0381; **pulldown-cmark 0.13.6** for
  RUSTSEC-2026-0414 and -0433. All of them turned `cargo deny` red.

## [0.4.4] - 2026-10-15

### Changed

- **The week's dependency bumps, landed as one.** tokio 1.53.1 → 1.53.3,
  hyper 1.11.1 → 1.12.0, libc 0.2.189 → 0.2.190; svelte 5.57.1 → 5.57.2,
  vite 8.3.1 → 8.3.4 and devalue 5.9.2 → 5.9.4 in the UI, whose bundle is
  rebuilt to match; shell-quote 1.10.0 → 1.12.0 and the pinned action SHAs.
  protox 0.9 → 0.10 comes along because it shipped after main last went green
  and `make outdated` would otherwise fail every PR. It also dedupes logos to
  0.16, which takes five exemptions out of `supply-chain/config.toml` (the
  rest move forward, the imported audits stay alone). Nothing in the on-disk
  format or the query surface moves.

### Security

- **rustls 0.23.45 → 0.23.46** for RUSTSEC-2026-0346 (`Debug` on client
  session values printed TLS secrets) and RUSTSEC-2026-0347 (buffered data
  sent to the outer server after an ECH rejection). Both landed the day the
  roundup merged and turned `cargo deny` red on main.

## [0.4.3] - 2026-09-30

### Changed

- **A shard no longer stops to watch its block reach the disk.** The flusher
  awaited `block::publish` inline, so each shard ran fill → seal → wait out
  eleven device barriers → fill, and for the whole of that wait it read
  nothing from its channel and freed no queue slot — which is exactly what
  admission blocks on. The publish now runs as one in-flight task per shard
  and the loop turns straight back to `recv_many`, so the next block's Arrow
  encode overlaps the current one's device time. **Durability is unchanged**:
  waiters are still acknowledged only after the rename, and the sequences a
  block is retiring stay in the log's pending set until then, so no sibling
  shard's watermark can advance past a block still in flight. One in flight
  and not more, bounded by a settle before the next publish, because a second
  would be a second sealed block resident per shard. A shard's sealed block
  also stays *readable* while it is renamed — it is on neither the disk nor
  the builder — which the reader-under-a-live-writer test is what caught.

- **An attribute table stops writing the value columns it never filled.**
  `ATTRS` carries one column per `AnyValue` variant and each row fills exactly
  one, so the rest are null down the whole block — and Arrow IPC writes an
  all-null `Binary` column as a full offsets buffer plus its validity bitmap.
  `bytes` and `ser` hold `BytesValue` and serialized slices and maps, which
  most telemetry never emits, and they cost 8.25 bytes a row to say so. They
  are dropped at stage time when the block filled neither. Only those two, and
  only as a trailing pair: every surviving column keeps the position the read
  path indexes it by, and they are the only ones no reader touches before
  consulting a row's type byte. No `FORMAT_VERSION` bump and no format break —
  a short attribute table is the tolerance the reader already needs for a
  table that is absent entirely. It is deliberately not done in the builder:
  the bloom filter and the zone map select attribute tables by schema
  identity, and a projection upstream would silently leave them out of both.

- **One number per quantity on the landing page, and a hero that leads with
  the job.** The page carried two ingest rates and two binary sizes: 1,537,875
  was the eight-connection peak quoted where the four-connection plateau
  figure belonged, and 6.06 MiB had been stale for two releases while the
  other six sites moved together — because `overrides/home.html` was the one
  binary-size site outside `BINARY_SIZE_SITES` in `xtask drift`. It is in the
  list now, which is the part that stops it recurring, and every figure the
  hero carries is registered in `measurements.kyaml` beside the sites that
  quote it. The vendor comparison chart is gone from the front page rather
  than re-captioned — it mixed hardware and record sizes across rows, and
  `docs/market.md` is where a cross-vendor claim belongs with its conditions
  attached. What is left is Mira's own connection sweep. The subtitle now says
  what you run and what you get before it says what shape the bytes are in.

- **The week's dependency bumps ship as one release, and one override dies
  with them.** Six Dependabot PRs folded in together: the cargo patch group
  (`hyper-rustls`, `hyper-util`, `thiserror`), `taiki-e/install-action` across
  all three workflows, the `rust:1-slim-bookworm` digest, the Svelte and Vite
  toolchain, and `markdownlint-cli2`. The tree is still 149 crates and the
  binary still 6.12 MiB, so none of it touches what ships. The one change
  worth naming is that `markdownlint-cli2` 0.23.3 moved off `smol-toml`
  1.7.0 — the version GHSA-7w5x-hrqm-74c2 is open against — so the root
  `overrides` block that had been holding `smol-toml` at 1.7.1+ by hand is
  gone, and npm resolves it the ordinary way.

### Added

- **`block::publish`'s eleven `F_FULLFSYNC` are priced, and they are not the
  ingest plateau.** Publishing one block costs eleven device-wide cache
  barriers — five tables, three sidecars, three directories — and the plateau
  write-up left the volume open as a candidate for why the flusher is slow.
  `scripts/measure/ab.sh` answers it: eight ABBA-interleaved pairs at
  thirty-two connections against the same tree built `--features
  weak-sync-ab`, which swaps every barrier for a plain `fsync(2)`. Throughput
  comes back a median 1.12x with the signs split 6 of 8, which under the
  measurement contract is **not quotable**; ack p50 comes back 1.65x on 8 of 8
  while the per-core rate does not move and cores busy goes 2.6 to 3.0. The
  barrier gates concurrency rather than costing CPU, so collapsing it is an
  ack-latency change and cannot carry a throughput argument — and the p50 win
  does not reach the tail. `docs/architecture/performance-barrier.md` is the
  write-up. The measurement arm is a compile-time feature, never a config key,
  because it trades the power-loss guarantee `sync_all` documents.

## [0.4.2] - 2026-09-22

### Changed

- **The week's dependency bumps, landed as one.** Arrow 59.3 → 60.0 across the
  workspace pin — `arrow-select` included, which the bot's own PR left behind
  on 59.3 and which is exactly the two-majors-of-`RecordBatch` break the pin
  exists to stop. With it come `arrow-cmp` and zstd 0.13 → 0.14, which takes
  the dependency graph from 148 crates to 149 everywhere it is published. Also
  tonic,
  tonic-prost and tonic-types 0.14.5 → 0.14.6, crc32fast 1.5.1 → 1.5.2, and
  the pinned action SHAs in CI, docs and release. Nothing in the on-disk
  format or the query surface moves; `supply-chain/config.toml` carries the
  exemptions forward, with the imported audits left alone.

## [0.4.1] - 2026-09-20

### Changed

- **The README and the landing page open on the terminal UI, recorded.** One
  GIF: the log list, a filter typed live, the service map, then the trace under
  the failure. A second one, in the README and `docs/agents.md`, is the other
  half of the story on the other surface: `render_rca` over `POST /mcp`,
  refusing a citation it cannot re-prove before it writes a word, then rendering
  the document with the record count beside every claim. Both are recordings
  rather than mock-ups — `scripts/tui-cast.py` drives the real thing on a pty
  against a running node and reads the capture back, so every number in them is
  that run's own. `make tui-cast` regenerates them.
- **The wordmark closes up.** The `a` read as a separate word: below the arm an
  `r` is only its stem, so the pair had a hole in it. The arm is shorter, the
  bowl is tucked under it, the scanline grid no longer cuts through the round
  terminals, and the tittle is the block cursor the hero already ends on. The
  docs favicon is now the same rust badge the web UI ships, so a tab from
  miradb.dev and a tab from a running instance carry one icon.

## [0.4.0] - 2026-09-20

### Added

- **`render_rca`**, the ninth MCP tool: the agent hands over its findings —
  summary, impact, timeline, root cause, evidence, what it ruled out,
  remediation, verification, a proposed alerting rule — and gets back markdown.
  Two things make it more than a template. Every evidence item carries a
  `trace_id` or a `query`, and Mira **re-runs it** with `limit: 0` before
  rendering, putting the row count beside the claim; a citation that matches
  nothing fails the call, naming the claim, and nothing is rendered or stored.
  And `prevention` is parsed by the same loader that reads `alerts.kyaml` at
  boot, so the rule in the document is one that will start. With `emit`, the
  write-up is ingested back into Mira as a log record with `event_name: rca` —
  searchable with `query_records`, framed by `correlate`, expired by the same
  retention. There is no incident store and no new dependency.
- **The operator exports Kubernetes Events and pod state to Mira as OTLP
  logs**, when `clusterEvents.endpoint` is set. `OOMKilled`, `ImagePullBackOff`
  and `FailedScheduling` are facts the kubelet holds and OTLP has never carried,
  so an RCA written from telemetry alone names the exception and misses the
  kill thirty seconds earlier that explains it. They land in the same blocks,
  keyed by `k8s.pod.uid` so they join the telemetry, and the one chart value
  creates the Role and sets the endpoint together. Off by default, read-only,
  and no counterpart that writes: Mira has no verb that changes a cluster, by
  decision rather than omission.

## [0.3.0] - 2026-09-16

### Added

- **`spec.route` on a `MiraCluster`** writes an `HTTPRoute` in front of the tier,
  attached to Gateways you already run. It names the parents and, optionally, the
  hostnames; the paths are derived — OTLP ingest and the merged read go to the
  proxy, everything else to a storage node, which is the only place the UI and
  `/mcp` are answered. Removing the field removes the route, and leaving it unset
  creates nothing, so a cluster without the Gateway API CRDs is unaffected.
- **`make demo-cluster`** — Kind, Envoy Gateway, the operator and a `MiraCluster`
  on `http://localhost:8080`, with an hour of seeded telemetry and a generator
  still producing. The UI, the query API and the MCP endpoint are all on that one
  address, behind the `HTTPRoute` the operator writes from `spec.route`.
  `make demo-cluster-down` deletes the cluster.

### Changed

- **The terminal UI is drawn by ratatui.** Every pane — list, detail, waterfall,
  service map, alerts, node and help — renders through a widget and a layout
  solver instead of the hand-rolled row writer, which clipped columns at `max`
  and so lost content while its unit tests stayed green. No backend is linked:
  `CrosstermBackend` would add crossterm, mio, signal-hook and parking_lot to do
  what `term.rs` already does, so `term.rs` keeps the pty, the raw mode, the
  resize handling and the key decoding, and its `Row` builder is deleted rather
  than wrapped. The port costs 145 KiB and 26 crates, 122 to 148; the release
  ships at 6.20 MiB.
- **The minimum supported Rust version is 1.88**, up from 1.85, which
  ratatui 0.30 requires.
- **The terminal UI says where the keys go.** The key bar names the pane `esc`
  returns to rather than saying `esc back`, drops the second rank of keys when
  the terminal is too narrow to hold them, and tells a scrollable pane that it
  scrolls. An empty pane now explains itself: a directory with no blocks in it
  points at `--data-dir` and `make demo`, and a window with no matching rows
  points at `]` and `/`. Help is grouped under six headings by what a reader is
  trying to do.

### Fixed

- **Retention emptied a data directory on a volume that had room to spare.**
  The free-space floor under the TTL was a bare ratio, so 10% of a 1 TB disk is
  100 GB and a machine sitting at 45 GB free was "nearly full": every block was
  dropped within a sweep of being written, and the only sign was a warning in
  the server log. The floor is now a ratio *and* a byte count, both of which
  have to agree before anything is unlinked. Small volumes behave exactly as
  before — the ratio is still the binding term there.
- **The operator's headless Service selected every pod under a `MiraCluster`**
  rather than the storage ones, so the proxy was in its endpoints. A client
  resolving the Service name — an `HTTPRoute` backend, say — reached the proxy on
  some connections and a storage node on others, and both answer
  `/api/v1/query`. The per-pod names (`tel-0.tel-headless`) were never affected.

## [0.2.0] - 2026-09-16

### Added

- **`mira completion <shell>`**, for bash, zsh, fish, PowerShell and elvish.
  Generated from the same command tree the parser and `--help` are built from,
  so a flag added to one is completable in all five without a second edit.

### Changed

- **The command line is parsed by clap.** The hand-rolled parser and the
  `USAGE` string it was checked against are gone; `--help` is rendered from the
  tree, and `docs/reference/cli.md` is generated by running the binary. Exit
  codes are unchanged — `mira: <sentence>` on stderr and 1 for a refusal, 0 and
  stdout for `-h` and `-V`. The binary grows 291 KiB, 5.77 MiB to 6.06 MiB, and
  the tree grows from 117 crates to 122.

### Removed

- **`mira <subcommand> -V`** no longer prints the version. `-V` is the root's,
  and `mira update --version <TAG>` needs that spelling for the tag it installs.

## [0.1.1] - 2026-09-16

### Fixed

- **A release verified everything and then failed on the last line.** The
  operator chart renders `image: "ghcr.io/trianalab/mira-operator:X.Y.Z"` with
  the quotes, and the step that proves a published chart names a published image
  looked for that line without them. Every artefact of `v0.1.0` shipped and was
  checked; only the check itself was wrong. Quotes are stripped before the match
  now, and it is a fixed string — the repository is a hostname, so its dots were
  metacharacters as well.

## [0.1.0] - 2026-09-16

### Added

- **`mira proxy`, one OTLP and query surface in front of N storage nodes, and
  it stores nothing.** The same binary under a subcommand, given a static
  `--replica http://host:port` list (or `proxy.replicas` in the file), serving
  the three OTLP endpoints and `/api/v1/query` on one HTTP listener. It needs no
  session store because the keyset cursor was already global: `(ts, node, seq,
  row)` where `node` is the block's `node_id` is a total order across every row
  on every replica, so the merge is a sort and a cut and the next page is exact
  with nothing remembered per reader. Zero new dependencies — `hyper`,
  `hyper-util` and `http-body-util` were already in the tree for webhooks. One
  failed replica fails the whole query rather than returning the others'
  rows, and `correlate`, `map`, `metrics/query`, `metrics/names` and `entities`
  answer **501 naming themselves**: each is built by walking one node's blocks,
  and a plausible subset with nothing in the response saying so is the failure
  this design has always refused.
- **Hash-based ingest routing, shipped alongside the proxy and never before
  it.** The proxy splits an export resource by resource on `resource_key`, the
  same 64-bit entity identity the storage layer already joins on, so every
  record describing one entity lands on one replica whatever batch it arrived
  in. `NO_IDENTITY` spreads by position instead of piling every unidentified
  sender onto replica zero. It buys nothing for the merged read; what it buys is
  that each replica's blocks stay entity-local, which is what the 501s above are
  waiting on.
- **`mira-operator`, a second binary that scales a Mira tier, and a
  `MiraCluster` CRD it reconciles.** A StatefulSet of storage nodes, a proxy
  Deployment in front of them, and a controller that reads `free_fraction` off
  every replica and adds one when the *fullest* is too full or drains one when
  *every* one is roomy. `spec.replicas` is a floor rather than a desired count:
  up is immediate, down only permits a drain the thresholds still have to
  authorise. It is a separate process on purpose — talking to the Kubernetes
  API means TLS means ~220 crates, none of which belongs in the binary a user
  runs to store telemetry, and principle 4 constrains *Mira*. Kill the operator
  and every pod keeps ingesting and serving; only the scaling stops.
- **`mira offload push`**, the drain half of scale-in: copy a departing
  replica's blocks to the offload target without unlinking them, since the
  volume they are on is about to be deleted anyway. The operator runs it as a
  Job against the claim the removed pod left behind, and deletes the claim only
  after that Job succeeds. A failed drain keeps the volume and parks the tier
  in `Degraded` rather than retrying into a different shape.
- **The operator's four test levels**, including the first end-to-end gate in
  the tree that builds a cluster: `make operator-apiserver` reconciles against
  whatever kubeconfig context is current (opt-in, because `cargo test` cannot
  start needing a cluster), and `make operator-e2e` builds a Kind cluster,
  installs the chart as published, and puts three signals through a stock
  collector into a tier the operator built. It found five bugs that the fake
  client could not, and carries its own coverage ratchet because `cargo
  llvm-cov --workspace` on the root manifest cannot reach a nested workspace.

- **`"cursors": "true"` on a search document** returns a `cursors` array beside
  `rows`, index-aligned and absent otherwise. Beside and not inside, because the
  rendered row *is* the OTLP record and a reader that did not ask for cursors
  should not step over one in every object. It is the only thing a storage node
  grew for the proxy: no hop flag, no peer set, no notion that it is part of
  one.

### Changed

- **The WAL mutex is not the ingest ceiling, and both of the fixes proposed for
  it are rejected.** `wal.lock_wait` at 82-84% of submit time reproduces, and
  `sample(1)` confirms it — 74,650 of 155,615 thread samples in
  `__psynch_mutexwait`. What does not follow is the rate that was read off it.
  One log per signal was built and measured (nine paired passes a shape, three
  sittings): the mutex time comes off and goes straight back on as write time,
  `wal.write` 1.9x and 2.4x, and throughput signs split at every shape, so no
  figure is quotable. Group commit is priced rather than built, because the
  envelope both fixes share is measurable directly — a RAM-disk log deletes the
  serialised section rather than shortening it and is worth 1.096x at
  thirty-two connections and nothing at ninety-six. With the log free,
  `submit.admit` goes from 0.000-0.002 ms to 92% of submit time: **ingest is
  bounded by the rate blocks seal and publish.** All of it on a laptop, labelled
  as such.

### Removed

- **The `mira` Helm chart, entirely.** It templated a Deployment with a
  replica count and no way to route between the replicas, which is a chart that
  cannot scale the thing it installs. `charts/mira-operator` is the only chart
  now; installing Mira means installing the operator and applying a
  `MiraCluster`.
- **`make e2e` and the compose file behind it.** One Mira behind one collector,
  asserted from a shell script. Everything it checked is checked by
  `make operator-e2e` — the same three signals through the same stock collector
  — but through a tier the operator built, so the reconciler, the chart, the CRD
  and the RBAC are all on the path rather than beside it.

### Fixed

- **Four RAM-disk figures are withdrawn in place** (0.291x, 0.296x, 0.117x,
  0.127x). Every one was ENOSPC: truncation fires once a minute, so no 20 s run
  reclaims a byte, and the faster arm fills the disk *because* it appends faster
  — the speedup the instrument exists to detect is what guarantees the failure
  that hides it. Both A/B scripts now assert `0 shed` before a number is read.

## [0.0.4] - 2026-09-13

### Added

- **Every published performance number is a variable.** `measurements.kyaml`
  holds all 35 of them once, with the 95 sites that quote each one listed
  beside it, and `make measurements-check` — now part of `ci-drift` — fails the
  build when a site and the registry disagree. `loadgen` grew `--records N`,
  which divides the rounds across the connections before the first byte goes
  out so the same command produces the same corpus on a slower box, and
  `--emit PATH`, which appends one JSON object per run keyed the way the
  registry is keyed. `scripts/measure/conn-sweep.sh` runs four connection
  counts three times each, and `make measurements-ingest RUN=…` takes the
  median per key across the passes, reports every site that now lies, and with
  `WRITE=1` updates the values — never the prose, because the sentence around a
  number is a claim a new number can invalidate. 12 of the 35 are marked
  `unscripted` rather than quietly presented as reproducible.
- **[A measurement contract](https://miradb.dev/internals/measurement/)**
  defining each of the four axes by numerator, denominator and what is inside
  the measurement, plus the five reasons a competitor's published figure is not
  the same quantity.

### Changed

- **A block's checksum is verified once per process, not once per open.** A
  published block never changes, so a scan that reopens the same corpus
  re-hashes bytes this process already hashed. `open_table` now consults a
  process-scoped map of `path -> (len, mtime, ino)`. The path alone is not
  enough, because `compact` renames a new table over an existing name, and the
  inode is what catches a restore that preserves both other fields. An entry is
  only recorded once the file has been untouched for longer than any
  filesystem's mtime granularity, so a corruption that preserves the length
  cannot slip in inside one mtime tick. Worth between a quarter and two fifths
  of a single block's read path and 1.47x on a trace lookup. **The guarantee is
  unchanged**: a corrupt block is still refused rather than served, and a
  restart re-verifies everything.
- **The path the "query at scale" gap named was taken, and the row stays
  open.** `docs/market.md` inferred that an unpruned scan was
  integrity-check-bound because 4,380 MiB in 885 ms is ~5 GB/s "which is what
  `crc32fast` does on this machine". Warm, it is nearer 27 GB/s — the agreement
  was a coincidence published as a mechanism. Measured on both sides of one run
  instead, re-verification is between a quarter and two fifths of a single
  block's read path and about 1.1x of a full-corpus scan. What that scan is
  bound by is whether the corpus fits in page cache. A paired A/B changing only
  the corpus size puts it at 27-64 ns/row over 9.6 GiB, where one binary ranges
  2.6x against itself and the two arms are not separable, against **8.9 ns/row
  over 5.01 GiB** — same binary, same predicate, ~187 K rows per block. The
  change that did move the unpruned scan is the one below it, reading fewer
  bytes rather than hashing them faster: opening the root table alone is
  **1.45x on logs and 1.88x on traces** over nine paired passes, or **1.8x and
  2.6x** for both changes together against 0.0.3. The row is still listed as a
  gap, because a page-cache-bound scan is not something either change fixes.
  `docs/architecture/performance.md` section 11 now carries a second, named sitting rather
  than folding the new numbers into the old table; `scan_cost_per_row` prints
  the checksum's share as a column of its own run so the next such claim is a
  measurement.
- **Merging a version bump is the release.** `make bump TO=X.Y.Z`, a pull
  request, merge — and that is all of it. `ci.yml`'s `tag` job runs downstream
  of both required contexts on a push to `main`, reads the version out of
  `Cargo.toml`, and pushes `vX.Y.Z` if that version is not tagged yet. The tag
  step that used to follow the merge had no decision left in it, which is
  exactly the kind of step that gets forgotten and leaves a merged release that
  never shipped. Nothing downstream of the tag moved: the tag is *dispatched*
  at `release.yml` rather than relied on to trigger it — a tag pushed with
  `GITHUB_TOKEN` starts no workflow, and `workflow_dispatch` is one of the two
  events exempt from that — so `publish=true`, the tag-versus-`Cargo.toml`
  assertion and the `refs/tags/` cosign identity pin are all unchanged, and
  there is no PAT, deploy key or app token to rotate. A hand-pushed tag still
  works and is now the recovery path.
- **The build's own checks are Rust.** `scripts/check_ci.py`,
  `scripts/check_drift.py` and `scripts/gen_reference.py` are `crates/xtask`,
  a workspace member that nothing in `mira`'s dependency graph can see — so the
  crate count and the binary are untouched, while `cargo fmt`, `cargo clippy
  -D warnings`, `cargo doc -D warnings` and `cargo test` now cover the checker
  that gates every merge. It was the one part of the build nothing checked, and
  a regex that quietly stops matching passes forever. `ci` and `drift` were
  verified byte-identical to the scripts they replace before those were
  deleted. The port fixed a real bug on the way: the gate graph check panicked
  on a workflow without a `push:` trigger.
- **`make build` builds the binary and the example separately.** In one cargo
  invocation the example's dev-dependencies unify into the normal graph, so the
  release binary carried `tokio/test-util` and tower middleware nothing serves:
  5.99 MiB against 5.63. The shipped size is the declared one again.
- **vite 8 in the UI build, and the two packages that had to move with it.**
  `vite` 7.3.6 to 8.3.0 could not install on its own:
  `@sveltejs/vite-plugin-svelte@6.2.4` peers with `vite ^6.3.0 || ^7.0.0`, so
  `npm ci` failed with `ERESOLVE` before a test ran. The plugin goes to 7.3.0,
  which accepts vite 8 and in turn peers with `svelte ^5.46.4`. On the way,
  `rollupOptions.output.inlineDynamicImports` is deprecated under vite 8 and is
  now `codeSplitting: false` — the same instruction, and a load-bearing one,
  because `src/ui.rs` names the built files in a const table and a second chunk
  would be a 404 rather than a slower page. The bundle is still one `app.js`
  (78.00 kB), one `app.css` (8.39 kB) and one `index.html`, and the 22 UI tests
  pass. `taiki-e/install-action` moves 2.87.9 to 2.87.10 in the same release.

### Removed

- **Python.** The three scripts above, `scripts/requirements.txt`, and the
  `python3 -c` one-liners in the `Makefile` — JSON parsing, the coverage badge's
  figure and two "wait until the data arrives" loops, now `xtask parse-json`,
  `xtask coverage-json` and `scripts/wait-for-signals.sh`. `mkdocs` is a Python
  program and still is; nothing else in the tree needs an interpreter.

### Fixed

- **`make bump` aborted on every invocation, which is to say the release path
  did not run.** Porting `bumped_changelog` from Python transliterated its
  pattern character for character, and `(?=^## \[)` is the one character
  sequence that does not survive the move: Python's `re` has look-ahead, the
  `regex` crate has none, and `xtask` panics on a pattern it cannot compile. So
  the first command of the release runbook died before reading a byte of
  `CHANGELOG.md`. It went unnoticed because 0.0.3 was cut by the Python script
  that the same release deleted, and nothing called the Rust one until now. The
  match is lazy up to the next header and consumes it instead of looking at it,
  and the extraction is a `unreleased_body` function with a test — the thing
  actually missing, since no test executed this path either.
- **One torn segment and the WAL never reclaimed another byte, for the life of
  the node.** `Wal::open` and `replay` both treat a half-written frame at the
  tail as the ordinary post-crash state and stop at it. `truncate` is the third
  reader of the same log and was the only one that propagated the error, so the
  whole sweep aborted — and `Wal::segments` is ordered oldest-first, so the tear
  hid every younger segment behind it and every later sweep failed at the same
  place. The ordinary crash this log exists to survive left a node whose
  write-ahead log could only grow.
- **A query's `from:` or `to:` could overflow into a window nobody asked for.**
  `config::duration` scaled with `n * scale` and `api::time_field` cast
  nanoseconds with `as i64` — both reached from `/api/v1/query` with whatever
  string arrived on the wire. `"1000000000000000000d"` parses as a `u64` and
  then wraps: a release build answered the query from the wrapped window, and a
  debug build panicked, which under `panic = "abort"` is the process. Both steps
  are checked now, and a duration too large to represent is a parse error like
  every other bad one.
- **The sweep behind every published ingest figure never checked whether it
  shed.** `measurements.kyaml` says of `ingest.records_per_s` that "the run
  asserts there were none", and no assertion existed: `wal-volume.sh`,
  `wal-split-ab.sh` and `proxy-ab.sh` each read the shed count and abort, and
  `conn-sweep.sh` — the one that produces the published corpus — did not. It
  matters in three directions at once, because a retried export's bytes are
  counted again in `ingest.wire_mib_s` and in `cost.hot_bytes_per_byte`'s
  denominator, and loadgen's 20 ms backoff sits inside the ack window. No figure
  is withdrawn: nothing suggests the published runs shed, only that nothing
  would have said so if they had. The guard is there for the next one.

## [0.0.3] - 2026-09-12

Two performance gaps that [the comparison page](docs/market.md) listed as having
a cause inside this repository and a path to closing it. Both paths were taken.
No format change: a 0.0.2 block directory is read by this binary and a block it
writes is read by 0.0.2.

### Added

- **`ingest.shards`** — the number of flusher tasks per signal, each owning its
  own block sequence. Defaults to `0`, meaning `(cores / 2).clamp(1, 16)`; six on
  a twelve-core machine. The block directory is the manifest and a sequence is
  just a filename, so nothing above the flusher had to learn that there is more
  than one of them.
- **`make bump TO=X.Y.Z`** writes every version site the release needs, and
  `make drift` reads the same `VERSION_SITES` table to check them. A gate kept
  separately from a writer drifts towards the writer, because the writer is what
  people run; three sites that were ungated prose — both `Cargo.toml` path-dep
  pins, `SECURITY.md` and the issue template's placeholder — became gated by
  becoming writable. A pattern that matches nothing is a failure, because a gate
  for a line that has moved is a gate that is off.

### Changed

- **Ingest throughput no longer falls away under connection count.** One flusher
  per signal meant every connection past the point where that consumer saturated
  bought contention rather than work, and the curve peaked at four connections
  and declined. It now climbs to a plateau at sixteen to thirty-two. Paired A/B
  on the same box, three passes a row: 1.19× at eight connections, 1.24× at
  sixteen, 1.41× at thirty-two and **1.55× at ninety-six**, where 734,142
  records/s became 1,136,941. Four connections and below are unchanged by
  design — dispatch is first fit from shard 0, so a node that never saturates one
  flusher never starts a second and goes on producing one block per seal window
  instead of six nearly-empty ones.
- **Peak resident memory fell with it**, which was not the goal: 689 MiB at four
  connections against 1,366 MiB. Six open blocks per signal is more block state
  than one, so the saving is the queue — the exports that used to sit in it are
  never resident at all.
- **`ingest.queue` is now a per-signal total rather than a per-shard depth.**
  Each shard gets `queue.div_ceil(shards)`, so raising the shard count does not
  multiply the worst-case resident cost. An operator who set `--queue` explicitly
  keeps the same memory bound they had.
- **The attribute scan is vectorised.** Per-row `attr_matches` is replaced by a
  predicate evaluated once per contiguous, binary-searched parent run, scattering
  into a `Vec<bool>` over root rows — no hash set anywhere. Measured against
  0.0.1 on one corpus, restart between: **6.7×** on a matching attribute value,
  **5.3×** on an unfiltered `limit 100`, **3.5×** on a substring that fills its
  limit, and on an eight-reader read mix 5.1× on the `attr` class p50 and 4.6× on
  `errors`, taking the whole mix from 40 to 50 queries/s. The metrics `series`
  class read slower in the mix and does not share this path at all — see
  **Fixed** below and
  [architecture section 11](docs/architecture/performance.md).
- **The WAL watermark is a set, not a high-water mark.** Shards seal out of
  order, so the highest sequence in a block says nothing about the ones below it.
  A block now claims the oldest sequence of its signal that nobody has published
  and that the block does not itself hold. Getting this wrong in the unsafe
  direction loses data silently, so section 9 states which way it is allowed to
  be wrong and why.

### Fixed

- **The published 175 ms figure for an unpruned full scan does not reproduce and
  has been withdrawn.** Re-measured across four predicates on both binaries, the
  row is 885 ms steady over 27.1 M rows and 137 blocks — better than 0.0.1's
  1,163 ms, and much worse than the number that had been printed. The
  re-measurement also changed the diagnosis: `scan_cost_per_row` prices predicate
  evaluation at 0.047–5.586 ns/row against 24–25 ns/row for the same block
  through the whole read path, so the unpruned scan is bound by the CRC32 every
  `Block::open` runs over the whole body, not by the scan.
- **The metrics attribute join was quadratic in a block's point count.**
  `collect_attrs` scanned the whole attribute table per parent and runs once per
  matched data point, so the metrics path kept precisely the shape the
  vectorisation above removed from the log path — missed because `series_open`
  loads its tables directly rather than through `query::Block::open`, and so
  never met `Attrs`. It uses it now. The new `series_cost_per_point` prices a
  point at a flat 0.9–1.1 µs where it used to rise with the point count: at
  50,000 points in a block, 1,582 ms became 53.9.
- **The `series` figure in the read mix is not a regression, and the note saying
  it was has been replaced with the measurement.** `series.rs` is byte-identical
  across this release and the only vectorised function it can reach is called
  from inside `q.terms.iter()`, which is empty for a query with no `where`. Two
  binaries differing only in the read path measure 449.7 ms against 445.1 and
  524.5 against 608.7 — both directions, all inside one binary's spread against
  itself. Mira does not keep regressions as loose notes, and it does not keep
  phantom ones either.
- The `ingest.shards` justification no longer claims `available_parallelism`
  cannot see a cgroup CPU quota. It can. The cases it genuinely cannot see —
  `cpu.shares`/`cpu.weight`, a pod with no quota on a large node, hyperthreads
  counted as cores — are what the knob is for.

## [0.0.2] - 2026-09-12

0.0.1 shipped the binary, the image and the chart. It did not ship the crates,
because the publish job did not exist yet — so this release exists mostly to
make `cargo install --locked miradb` true.

### Added

- **Published on crates.io**: `cargo install --locked miradb` installs the
  `mira` binary, and [`miradb-core`](https://docs.rs/miradb-core) and
  [`miradb-proto`](https://docs.rs/miradb-proto) are there for embedding the
  engine. The release workflow publishes them after the GitHub Release exists
  and `verify-release` resolves all three out of the sparse index.
- **`make ci` runs the whole pipeline on your machine.** Every leg is a
  `make ci-*` target in `ci.mk`, `.github/workflows/ci.yml` is a dispatcher
  over that file, and `scripts/check_ci.py` fails the build on any `run:` step
  that is not one — so a red leg is reproducible with one command rather than
  by pushing again. `make ci-changes` says which legs a diff needs.
- **The chart reference, contributing guide, security policy and code of
  conduct are pages on the site**, not files on a code host. Nothing in the
  documentation's body content links out to GitHub any more.

### Changed

- The three packages are named `miradb`, `miradb-core` and `miradb-proto`
  rather than `mira`, `mira-core` and `mira-proto` — `mira` on crates.io is an
  unrelated crate from 2024. Nothing else moved: the binary is still `mira`,
  the dependency keys and `use` paths are still `mira_core` / `mira_proto`, and
  no source file changed. `cargo test -p mira` is now `-p miradb`.
- **The README's coverage badge is the measured figure, not the ratchet.** It
  reads [miradb.dev/coverage.json](https://miradb.dev/coverage.json), which the
  deploy that publishes the site writes from its own `cargo llvm-cov` run, and
  the file records the commit it measured. `COVERAGE_MIN` is unchanged and
  still enforced on every code PR; it was always a floor rather than a
  measurement, and the badge no longer pretends otherwise.
- The README states the value rather than the design, and every badge on it is
  now something a reader can check.

### Fixed

- **The first release of a `ghcr.io` package is private, and nothing in a
  workflow can change that** — so 0.0.1 published an image and a chart that
  answered `DENIED` to everyone, in a run that was green because every step had
  logged in first. `verify-release` now asks for an anonymous pull token before
  it authenticates, for both coordinates, and fails the release if either is
  refused. Both 0.0.1 coordinates are public now.
- `mira update` names the tool it could not find when there is no shell to run
  the installer with, instead of failing with the installer's own error about
  something else.

## [0.0.1] - 2026-09-12

First tagged release. Everything below is the initial cut rather than a
delta — there is no previous version to have changed from.

### Added

- **OTLP ingest for logs, traces and metrics** over OTLP/gRPC `4317` and
  OTLP/HTTP `4318`, protobuf or proto3-JSON, plain or gzipped — which is what a
  stock OpenTelemetry Collector sends, since both its OTLP exporters compress
  by default.
- **Storage as the OTAP star schema in Apache Arrow IPC.** Blocks are
  immutable, sealed on size or age, published by rename, and read back out of
  `mmap` with no buffer copies on the hot tier — asserted by a test that walks
  every buffer of every column and requires all of them to point inside the
  mapping.
- **Durable acknowledgement, on a write-ahead log.** An export is acked once its
  bytes are in the log's page cache — p50 7 µs — and the log is fsynced on a
  timer rather than per batch. With `ingest.wal` off the ack waits for the block
  itself to be fsynced and renamed, which is durable on the same terms and two
  orders of magnitude slower (p50 657 ms). Read-your-writes holds either way,
  because a query reads the open block as well as the published ones.
- **Block pruning.** The directory name is the time index, and a Bloom sidecar
  per block answers "could this hold that trace id, that attribute value"
  before anything is opened. A damaged or missing sidecar reads as "scan me".
- **A cold tier in the same format.** The retention sweep rewrites aged blocks
  ZSTD-compressed in place, to about 0.12 of their size. The codec is per-batch
  IPC metadata, so no reader is told which tier it is on, and an interrupted
  rewrite leaves a directory that still reads correctly.
- **Retention by unlink**, dropping whole block directories; in-flight readers
  keep working, guaranteed by POSIX.
- **A query API** on `POST /api/v1/query`: attribute predicates, time bounds,
  keyset pagination via `next`/`after`, and a `stats` object per response that
  makes the pruning visible. An unknown top-level key is refused by name rather
  than answered over the unfiltered window.
- **MCP on `/mcp`** — eight tools over JSON-RPC 2.0 (`query_records`,
  `get_trace`, `query_metric`, `list_metrics`, `correlate`, `service_map`,
  `list_services`, `list_alerts`), no session id, so any replica can answer any
  call, through the same read path the UI uses. Wiring and a worked
  investigation: [`docs/agents.md`](docs/agents.md).
- **The frame algebra**, `POST /api/v1/correlate`: a filter in, and the region
  of telemetry around it out — the real time extent, the traces those records
  belong to, and the entities that took part. Every operation on a frame returns
  a frame, so an investigation is a walk with no illegal state in it.
- **A service map computed on read**, `POST /api/v1/map`, out of the same join.
  No metrics generator, no second write path, nothing to deploy beside it.
- **Alerting**, KYAML rules that embed a query document verbatim and threshold
  it as a count or as a ratio of two counts — which covers percentiles exactly
  rather than approximately, since `p95(d) > 250ms` *is*
  `|{d > 250ms}| / |d| > 5%`. Webhook dispatch, with TLS behind a Cargo feature
  so the default build carries no rustls.
- **A browser UI served from the binary** — records, trace waterfalls and
  metric charts out of `include_bytes!`, with the built bundle committed under
  `crates/mira/ui/dist` so there is no Node toolchain in the build.
- **A terminal UI**, `mira mira`: the same tabs, filter grammar and trace
  waterfall over `termios` raw mode and ANSI, with no TUI framework and zero
  crates added — plus the frame, the service map, the alert rules and a node
  view (uptime, peak RSS, disk headroom, bytes on disk per row per signal). It
  reads a running replica over `--addr` or a block directory in-process over
  `--data-dir`, so a detached volume is still readable with nothing running.
- **Correlation edges on the read path** — a span comes back with its events
  and links, a metric series with the exemplars naming the traces behind it.
- **Nested attributes and structured log bodies** decoded from OTLP `AnyValue`
  and returned as nested JSON by the query API and MCP, printed inline by both
  UIs.
- **KYAML configuration** with `${env:VAR,default}` interpolation, every flag
  also settable from the file — [`docs/config.md`](docs/config.md) is the whole
  surface.
- **SIGTERM drains**: stop accepting, let in-flight exports reach their ack,
  seal and publish the open blocks, exit.
- **`/health` and `/readyz`**, the same 200 and the same JSON body of per-signal
  `shed` and `failed` counts, neither of which opens the block directory. A path
  the binary does not serve is a 404.
- **Two active replicas on one host** sharing a data directory with no
  coordination: the block name carries a node id derived from `--node`, so
  publishes are independent renames and either replica's scan sees both.
- **A startup refusal on network filesystems.** `mmap` over NFS, SMB or CephFS
  turns a server hiccup into `SIGBUS`; a `statfs` at startup names the
  filesystem and says what to point `--data-dir` at instead. FUSE warns rather
  than refuses.
- **A load harness**, `cargo run --release --example loadgen`, that scores all
  four performance axes in one run: ingest throughput, ack latency, six classes
  of query latency to p999, peak resident set and bytes on disk per record.
- **A differential test for the query engine** — random stores, random queries
  and a reference model sharing no code with the engine, seeded so a failure
  replays exactly.
- **A distroless Docker image**, one binary and one volume, on
  `base-nossl-debian12` plus the one library the binary actually needs.
- **A Helm chart**, `charts/mira`, published as a signed OCI artifact to
  `oci://ghcr.io/trianalab/charts/mira` and listed on
  [Artifact Hub](https://artifacthub.io/packages/helm/mira/mira), with a closed
  `values.schema.json` and the ownership metadata pushed alongside it.
- **An install script**, `curl -fsSL https://miradb.dev/install.sh | bash`, which picks the
  target triple, checks `SHA256SUMS` and verifies the SLSA provenance
  attestation when the GitHub CLI is on `PATH`.

### Security

- `cargo-deny` gates advisories, licences, bans and sources in CI; `Cargo.lock`
  is committed and the documented install path is `cargo install --locked`.
- A pull request that can change the image builds it and scans it with Trivy at
  HIGH and CRITICAL, fixable only — the same image the release publishes, from
  the same prebuilt binary.
- The image and the chart each carry a keyless cosign signature; the tarballs,
  the CycloneDX SBOM and `SHA256SUMS` are covered by one SLSA provenance
  attestation over the release. The install script checks `SHA256SUMS` and, when
  the GitHub CLI is present, verifies that attestation before it moves anything
  into place.
- Reporting is GitHub private vulnerability reporting — see
  [`SECURITY.md`](SECURITY.md).

### Known limitations

Tracked here because they are the difference between what the README promises
and what a reader might assume;
[`docs/architecture/corrections.md`](docs/architecture/corrections.md) section 0.1 is the authoritative
list.

- Ingestion is allocation-lean, not zero-copy: `prost` memcpies every string.
- No block cache — every query re-opens and re-CRCs the blocks it touches.
- No cross-replica query fan-out, and no peer list to configure.
- No entity *predicate* in the query document. Every block stores each
  resource's entity key and `/api/v1/entities` lists them, but no filter
  selects on one.
- No `F_FULLFSYNC` fallback for volumes that answer `EINVAL`/`ENOTSUP`.
- No authentication, authorisation or TLS. Mira expects to sit behind something
  that has them.

[Unreleased]: https://github.com/TrianaLab/mira/compare/v0.4.6...HEAD
[0.4.6]: https://github.com/TrianaLab/mira/compare/v0.4.5...v0.4.6
[0.4.5]: https://github.com/TrianaLab/mira/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/TrianaLab/mira/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/TrianaLab/mira/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/TrianaLab/mira/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/TrianaLab/mira/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/TrianaLab/mira/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/TrianaLab/mira/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/TrianaLab/mira/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/TrianaLab/mira/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/TrianaLab/mira/compare/v0.0.4...v0.1.0
[0.0.4]: https://github.com/TrianaLab/mira/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/TrianaLab/mira/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/TrianaLab/mira/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/TrianaLab/mira/releases/tag/v0.0.1
