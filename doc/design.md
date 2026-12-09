# go-data-player: preliminary design

**Status:** Preliminary — written to be cross-checked against a first recording generator.

`go-data-player` is a data provider that plays back pre-recorded scenarios from multiple
viewpoints. It implements the data provider contract (currently drafted in
`elastic/horde`, `docs/data-provider.md`); this document uses that contract's vocabulary —
scenario, simulation, viewpoint, stream, position, Advance — and does not repeat its
definitions.

The most important section for a generator author is [Recording format](#recording-format):
it is everything a recording must satisfy for the player to play it back.

---

## Table of Contents

- [Scope](#scope)
- [Mapping onto the contract](#mapping-onto-the-contract)
- [Recording format](#recording-format)
- [Playback](#playback)
- [The floor, and what the player does for it](#the-floor-and-what-the-player-does-for-it)
- [Fidelity](#fidelity)
- [Describe and capacities](#describe-and-capacities)
- [Configuration and storage](#configuration-and-storage)
- [Go API](#go-api)
- [Repository layout](#repository-layout)
- [Open questions](#open-questions)

---

## Scope

The player replays recordings as they are. It does not generate, mutate or enrich content
beyond what the contract requires — new timestamps and the requesting drone's identity.

Assumptions for this first version:

- **One drones deployment per scenario.** No two drones share a viewpoint.
- **Drones beyond the recorded viewpoints stay idle.** Their streams are reported as
  unsupported; the drones keep running and emit nothing.
- **Scale is not a goal yet.** Correctness and a clear recording format come first.

---

## Mapping onto the contract

| contract | player |
|---|---|
| scenario | a top-level directory of the recording root |
| simulation | one recording of that scenario: a subdirectory, `0`, `1`, … |
| simulation seed | selects a simulation: `fnv64a(seed) mod simulation count` |
| viewpoint | one recorded agent: a file in the simulation directory |
| viewpoint index | selects the file with the same number; beyond the last one, the viewpoint has no streams |
| stream | the documents of that file belonging to one data stream |
| target | `data_stream.type` and `data_stream.dataset` of those documents |
| simulation capacity | the number of simulation directories |
| viewpoint capacity | per stream, the number of viewpoints carrying it, in the smallest simulation |

The seed-to-simulation mapping is part of the player's reproducibility guarantee: the
hash function and the modulo rule must never change, or the same seed would select a
different recording.

---

## Recording format

### Layout

```
<root>/
  <scenario>/                     scenario identifier, e.g. cisco-asa-branch-offices
    <simulation>/                 0, 1, 2, … contiguous from 0
      simulation.json             manifest, see below
      <viewpoint>.ndjson[.gz]     0.ndjson, 1.ndjson, … contiguous from 0
```

- Scenario identifiers are directory names, and are the stable identifiers the contract
  asks for: renaming a directory renames the scenario.
- Simulations and viewpoints are numbered in decimal, without padding, contiguously from
  `0`. A gap is an error.
- A viewpoint file is NDJSON, optionally gzip-compressed (`.ndjson.gz`).

### The manifest

Each simulation carries a `simulation.json`, written by the generator:

```json
{
  "start": "2026-11-20T09:00:00Z",
  "end": "2026-11-20T10:00:00Z",
  "viewpoints": [
    { "file": "0.ndjson.gz", "streams": ["logs-cisco_asa.log"] },
    { "file": "1.ndjson.gz", "streams": ["logs-cisco_asa.log", "logs-endpoint.events.process"] }
  ]
}
```

| field | meaning |
|---|---|
| `start` | the instant the recording begins; the anchor of [time shifting](#time-shifting) |
| `end` | the instant it ends; no document may be at or after it |
| `viewpoints[].file` | the file of viewpoint *i*, in index order |
| `viewpoints[].streams` | the data streams the file contains, as `type-dataset` |

The manifest exists so that [Describe](#describe-and-capacities) is a few small reads, not
a scan of every recording, and so that the recording's time anchor is explicit rather than
inferred. `start` is the recording's start, not its first document: a recording may
legitimately begin with silence.

### Documents

Each line is one document, as the recorded agent **sent** it.

| requirement | why |
|---|---|
| **pre-ingest**: the document as the agent emitted it, before any ingest pipeline ran | the player's output is written into the data stream and goes through its pipeline again — see [open question 2](#open-questions) |
| `@timestamp` present, RFC 3339 | the only field the player re-times |
| lines sorted by `@timestamp`, ascending, across all streams of the file | the player plays one timeline per viewpoint; it rejects an unsorted file rather than sorting it |
| `@timestamp` within `[start, end)` of the manifest | anything else is outside the recording |
| `data_stream.type` and `data_stream.dataset` present | they route each document to its stream and name its target |
| `agent.id` and `agent.name` present | they are replaced; their presence proves the document came from one agent |
| observer documents tagged `forwarded` | that is how the player knows not to replace `host.name` — see [Identity](#identity) |
| every document of the file from **one** agent | a viewpoint is one agent |
| every viewpoint of a simulation recorded over the **same** period, of the same environment | that is what makes viewpoints [consistent](#the-floor-and-what-the-player-does-for-it) |

`data_stream.namespace` may have any value; the player replaces it with the namespace the
client asks for.

A stream's package and stream name are derived from its dataset by splitting at the first
dot: `cisco_asa.log` is package `cisco_asa`, stream `log`; `endpoint.events.process` is
package `endpoint`, stream `events.process`.

---

## Playback

### Loading

A viewpoint's file is read when the viewpoint is opened: decompressed, validated, and split
into one ordered list of documents per stream. Nothing is shared between viewpoints, since
no two drones share one. Memory is therefore proportional to the recordings of the drones a
process hosts, not to the whole scenario.

### Time shifting

Every document is moved by one **offset per simulation**:

```
offset    = epoch − manifest.start
played_at = recorded @timestamp + offset
```

The **epoch** is the instant the recording's `start` is mapped to. It must be the same for
every viewpoint of a simulation: if two drones anchored the same recording at different
instants, an event one of them sees would be displaced relative to the event it caused in
the other, breaking both consistency and causal order across viewpoints.

The player takes the epoch from the stream's **start time**, the contract's optional
parameter, and expects every stream of a simulation to be installed with the same one —
for instance the instant the drones were enrolled. A stream installed without a start time
is anchored at the `to` of its first request instead; that works for a single drone, but
loses alignment across drones. See [open question 1](#open-questions).

A drone installed after the epoch — a stream added by a policy change, a drone restarted —
starts with its position at the epoch and catches up, so it plays exactly what the others
played.

### Advancing

A stream's position is an index into its ordered documents. `Advance(to, ceiling)`:

1. takes documents in order while their `played_at` is before `to` and their cumulative
   size does not exceed the ceiling;
2. hands each to the client, after [identity](#identity) is stamped and `@timestamp` and
   `data_stream.namespace` are rewritten;
3. moves the position past each document the client accepts, and stops at the first it
   refuses;
4. reports the documents and bytes delivered, and the lag: `to` minus the `played_at` of
   the next undelivered document, or zero when there is none before `to`.

A single document larger than the ceiling is still delivered when it is the next one, so a
stream can never be stuck behind it.

Content is scheduled, never fungible: when the span is wider than the ceiling, the player
delivers the oldest part and advances honestly. A stream configured below the recording's
density falls behind for good; one configured above it catches up after a backoff.

### End of the recording

When a stream reaches `end`, it has nothing more to deliver, and every later request
returns no documents and no lag. Looping — starting the recording over, shifted by its
duration — is deliberately not the default: whatever was in progress at the end would
restart out of nowhere, breaking causal order at the boundary, and every identifier in the
recording would repeat. See [open question 3](#open-questions).

### Identity

On every document:

- `agent.id` and `agent.name` are replaced with the viewpoint's identity, and so is
  `elastic_agent.id` when present, since it carries the same agent id.
- `host.name` is replaced only when the document is **not** tagged `forwarded`. A forwarded
  document's host is the device that sent the data, and is left as recorded.

---

## The floor, and what the player does for it

| contract | how |
|---|---|
| Identity | stamped on every document, as above |
| Coherent | inherited: one viewpoint is one recorded agent |
| Consistent | inherited from recording all viewpoints of a simulation over the same period, and preserved by one offset per simulation |
| Reproducible | the seed-to-simulation mapping is fixed, and playback is deterministic |
| In span | only documents with `played_at` in the span are delivered |
| Causal order | one offset per simulation preserves the recorded order within and across viewpoints; nothing is skipped or reordered |

## Fidelity

None beyond what the recording already carries, and the player says so through its
capacities. In particular it does not rewrite per-entity identifiers or re-time any field
other than `@timestamp`: `event.created`, `event.start`, `process.start` and the like keep
their recorded values. See [open question 4](#open-questions).

---

## Describe and capacities

Describe reads the manifests only:

- one scenario per top-level directory;
- its simulation capacity is the number of simulation directories;
- its streams are the union of the manifests' streams, each with a viewpoint capacity of
  the number of viewpoints carrying it, in the simulation where that number is smallest —
  since any seed may select any simulation.

A recording with one simulation reports a simulation capacity of 1: every seed selects the
same history, and the user should know before planning several runs.

---

## Configuration and storage

The player is configured with a URL:

| URL | storage |
|---|---|
| `file:///data/recordings` | a local directory, used as is |
| `gs://bucket/prefix`, `s3://bucket/prefix` | later: copied once per pod into a local directory at start-up, then used as one |

Playback only ever reads a local directory. Fetching from a bucket is a step before it,
so the player's playback code never sees a bucket, and a pod downloads a scenario once
however many drones it hosts.

---

## Go API

The player exposes its own types, shaped like the contract. A client such as Horde adapts
them to its binding of the contract; the player depends on nothing but the standard
library.

```go
package player

func Open(config string) (*Player, error)

func (p *Player) Describe(ctx context.Context) (Description, error)
func (p *Player) Simulation(ctx context.Context, scenario, seed string) (*Simulation, error)

func (s *Simulation) Viewpoint(ctx context.Context, index uint64, id Identity) (*Viewpoint, error)
func (s *Simulation) Close() error

func (v *Viewpoint) Stream(ctx context.Context, ref StreamRef, rate uint64, opts ...StreamOption) (*Stream, error)
func (v *Viewpoint) Close() error

func (s *Stream) Target() Target
func (s *Stream) Advance(ctx context.Context, to time.Time, maxBytes int64, accept func(doc []byte) error) (Progress, error)
func (s *Stream) Close() error

func WithStartTime(t time.Time) StreamOption

var (
	ErrUnknownScenario   = errors.New("unknown scenario")
	ErrUnsupportedStream = errors.New("unsupported stream")
)
```

`accept` returning an error is the client refusing a document; the player never retains a
document after handing it over.

---

## Repository layout

```
go.mod                      module github.com/elastic/go-data-player, stdlib only
player/                     the library
cmd/go-data-player/         a CLI
testdata/                   a small recorded scenario, used by the tests
doc/                        this document
```

The CLI exists mostly for generator authors:

| command | does |
|---|---|
| `go-data-player validate <root>` | checks a recording against [Recording format](#recording-format) and reports every violation |
| `go-data-player describe <url>` | prints what Describe would return |
| `go-data-player play <url> <scenario> <seed> <viewpoint>` | plays one viewpoint to stdout, as a client would receive it |

`validate` is the cross-check: a generator is compatible when its output validates.

---

## Open questions

1. **A simulation epoch in the contract.** Viewpoints of one simulation agree only if
   they share a time anchor, and the contract has none: a stream starts at its own start
   time or first request. The player works around it by expecting every stream of a
   simulation to carry the same start time. The cleaner fix is a contract change: an epoch
   given when a simulation is opened, shared by every viewpoint in it. This is not specific
   to the player — any provider of scheduled content with several viewpoints needs it.
2. **Pre-ingest recordings.** The player's output goes through the data stream's ingest
   pipeline, so recordings must be what agents send, not what Elasticsearch stores.
   Exporting documents from a cluster yields the latter, and re-ingesting them may fail or
   double-process. Where pre-ingest documents come from — an agent writing to a file,
   Rally's raw corpora, something else — is the first thing to settle with a generator.
3. **End of the recording.** Stop, as designed, or loop as an option, accepting a broken
   causal chain at the boundary and repeated identifiers?
4. **Other time fields.** Only `@timestamp` is re-timed. Should a configurable list of
   other fields be shifted by the same offset?
5. **More identity fields.** `agent.ephemeral_id`, and `host.hostname` on host-centric
   streams, keep their recorded values. Should they follow the viewpoint's identity?
6. **The rate a recording needs.** A stream keeps up only if its configured rate is at
   least the recording's density. Should the manifest carry each stream's average rate, so
   a client can configure it rather than guess?
