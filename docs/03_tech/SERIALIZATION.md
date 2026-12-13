# Serialization

> **Owner:** core (state format) + net (protocol) · **Status:** decided (D-004) · **Updated:** 2026-12-13
> Agents: read §4–5 (what to use, mandatory rules); §1–3 and §7 are reference. Related: REQ-NET-05, REQ-NET-08, REQ-DET.
> Format facts checked 2026-12-13: postcard via Context7 (docs.rs); bitcode and rkyv via their GitHub READMEs; speed and size from [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (updated 2026-12-08).

## 1. What it is
Serialization turns in-memory structures (`GameState`, `Command`) into **bytes** (and back) to send over the network, write to a file or hash.
Two layers in Rust: **`serde`** — the common interface (`#[derive(Serialize, Deserialize)]`); **format** — the library that lays out the bytes (`postcard`, `bitcode`, `ron`, …). The format can change without touching the structs. Exceptions: `bitcode` and `rkyv` have their own derives (bitcode also has a serde mode).

## 2. Where we serialize

| # | What | How often | Size | What matters |
|---|---|---|---|---|
| S1 | **Turn commands** over the network | every turn | bytes–KB | compactness (REQ-NET-04/05) |
| S2 | **Snapshot** of `GameState` for reconnect/desync recovery | rare | 100s KB – MB | ≤ 1 MB compressed (REQ-NET-05) |
| S3 | **State hash** | every turn | — | **identical bytes on every machine** (REQ-DET); fast (REQ-PERF-01) |
| S4 | **Saves and replays** | rare | MB / KB | versioning |
| S5 | **Balance data** (units, buildings) | at startup | KB | easy to edit by humans and AI chats, clean git diffs |
| S6 | **Desync dump** | on error | MB | readable by the diff tool in `tools/` |

## 3. Candidates

### Metrics: rust_serialization_benchmark (2026-12-08)
**mk48** dataset — state updates of the online game mk48.io, closest to our `GameState`. Lower is better.

| Format | Serialize | Deserialize | Size | After zstd |
|---|---|---|---|---|
| **bitcode 0.6.9** | 0.61 ms | 2.07 ms | 971 KB | **850 KB** |
| **postcard 1.2.0** | 1.42 ms | 3.38 ms | 1,311 KB | 1,041 KB |
| **rkyv 0.8.18** | 0.76 ms | 1.85 ms (unvalidated) / 2.38 ms (validated); zero-copy access ~0.18 µs | 2,076 KB | 1,210 KB |
| borsh 1.8.1 | 1.66 ms | 2.60 ms | 1,522 KB | 1,039 KB |
| serde_json | 13.0 ms | 24.2 ms | 9,390 KB | 1,843 KB |
| ron 0.12.3 | 31.2 ms | 107 ms | 8,678 KB | 1,826 KB |

**minecraft_savedata** (Minecraft player saves): bitcode 328 KB / postcard 367 KB / rkyv 604 KB; serialize 0.10 / 0.30 / 0.24 ms.
On ~1 MB of data **every binary format takes a few milliseconds**; our turn budget is 100 ms. Speed barely matters; **format stability, simplicity and size** do (§7).

### postcard — **primary**
- Since 1.0 the wire format is **documented and stable** (docs.rs, `spec/` in the repo): bytes written today will read in years.
- Integers wider than 8 bits are **varint**: small numbers take 1 byte → commands like "unit 17 → tile (12, 40)" are tiny.
- Via `serde`; 117 M downloads, actively maintained (2026-11-29).
- Downside: **not self-describing** (no field names in bytes) → adding a field breaks old data without migration (§5).

### bitcode — network snapshots only, after M1 measurement (D-004)
- Smallest and fastest above. **But its README lists format stability across major versions as a non-goal** → saves could break on a crate update. Fine for the network, where both sides must have the same version anyway (REQ-NET-08). Never for saves (S4).

### rkyv — not now
- Zero-copy: read data **directly from bytes** (~0.18 µs vs milliseconds), with validation (`bytecheck`). But 1.6–2× bigger than postcard on mk48; harder to use (archived types, separate derives, alignment and validation). Only if we ever need instant opening of huge saves.

### bincode — **banned**
Unmaintained: archived repo, 3.0.0 tombstone, RUSTSEC-2025-0141. If it shows up in internet examples or an AI chat's answer — replace with postcard.

### RON — balance data
- Text format with Rust-like syntax (enums, tuples, `Option`); humans and AI chats edit it like code.
- Slow (100s of ms per MB), but balance data is KBs, loaded once. TOML is more familiar but expresses enums and nesting worse.

## 4. What to use (decided)

| # | What | Format | Compression |
|---|---|---|---|
| S1 | Commands | **postcard** | none |
| S2 | Snapshot (reconnect/desync) | **postcard**; **bitcode** if the M1 measurement shows a size win (D-004) | **zstd** |
| S3 | State hash | hash of the **postcard bytes** of `GameState` | — |
| S4 | Saves / replays | **postcard** in a versioned envelope (§5); replay = seed + all commands | zstd |
| S5 | Balance data | **RON** (files in `data/`) | — |
| S6 | Desync dump | postcard + a human-readable RON/JSON dump next to it | zstd |

## 5. Rules (mandatory)

**Byte determinism (REQ-DET):**
- **No `HashMap`/`HashSet`** in serialized state: random iteration order → same state, different bytes and hash. Use `BTreeMap`, `IndexMap`, sorted `Vec`.
- No float. Fixed-point types serialize as integers.
- Fields serialize in declaration order → **never reorder fields** without bumping the format version.
- Never serialize Bevy `Entity` (its format changed in 0.20; we use our own IDs).

**Versioning (REQ-NET-08, S4):**
- Every file/snapshot is an **envelope**: `magic` (signature bytes) + `format_version` + `game_version` + `data_hash` (balance files hash) + payload.
- **Network:** versions must match exactly, otherwise a clear error on connect. No migrations over the network.
- **Saves:** on struct changes, bump `format_version` and write a migration `vN → vN+1`; old types live in `legacy::vN` (unless we decide saves don't survive updates — §8).
- Any change to serialized structs goes under "Breaking changes" in the handoff.

**Hash (S3):**
- Fast non-cryptographic 64/128-bit hash (e.g. the xxHash family, `xxhash-rust`). No tamper protection needed, only comparison.
- Per-subsystem hashes for diagnostics: map, units, cities, players, RNG (NETCODE.md).
- If full serialization every turn eats the budget noticeably → incremental hashing (perf task, after measurements).

## 6. How we check (TESTING.md)
- `state → postcard → state` gives an identical state and hash (round-trip).
- Golden files: reference serialized states in the repo; test fails if bytes change without a `format_version` bump.
- Late-game snapshot on the largest map ≤ 1 MB after zstd (REQ-NET-05). Measure in M1.

## 7. Why format speed barely matters (math)
- Turn commands are bytes/KB → microseconds in any format.
- ~1 MB snapshot: postcard vs bitcode serialization differs by ≈ 2 ms, while transfer at 256 kbit/s (REQ-NET-04) takes ~26–33 s. **Size decides, not speed** → measure our snapshot size in M1 (ROADMAP.md).
- Reconnect-time levers, biggest first: compactness of `GameState` itself → zstd level → format choice.

## 8. Open questions
- Must saves survive game updates, or is "a save works only in its own version" enough for the group? If enough — no migrations at all, much simpler.
