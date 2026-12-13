# Stack analysis for our 4X

> **Owner:** shared · **Status:** current as of 2026-12-13 · **Updated:** 2026-12-13 · **Reference — search, don't read at session start.**
> Decisions already taken from this: D-002…D-007 (DECISIONS.md).

Data collected **2026-12-13**. GitHub and crates.io numbers were taken that day from their public APIs (`api.github.com/repos/...`, `/search/repositories`, `crates.io/api/v1/crates/...`, `/api/v1/summary`); everything else links to a source. Where no data was found, it says so.

## 0. Criteria (from [REQUIREMENTS.md](../01_product/REQUIREMENTS.md))

| # | Criterion | Weight | Why |
|---|---|---|---|
| K1 | Simulation determinism (lockstep, hashes, reconnect) | high | Civ 5's main pain is desyncs |
| K2 | UI volume and convenience (panels, tooltips, lists) | high | Most of a 4X client's work |
| K3 | Iteration speed | high | Hobby project, few hands |
| K4 | Performance of AI turns / pathfinding | medium | Map and 6 players, not an RTS |
| K5 | Ecosystem maturity and stability | medium | Don't want to rewrite on every update |
| K6 | Easy distribution to 6 people | low | Private game |
| K7 | How well AI chats work with the code | medium | Several Claude chats work in parallel (WORKFLOW.md) |

---

## 1. Language: C++ vs Rust vs Odin

Three candidates: native code, no GC, suited to games. Zig shown for scale only.

### 1.1 Summary

| | **C++** | **Rust** | **Odin** |
|---|---|---|---|
| Runtime speed | baseline | ≈ C++, 0–13% gap (1.2) | no independent benchmark found; LLVM backend like clang and Rust |
| Compile speed, synthetic, µs/function | clang++ 84 / g++ 461–548 | 184 | 105 (1.3) |
| Hot reload | Live++ (paid), Unreal Live Coding | subsecond — experimental (1.3) | DLL reload, community template (1.3) |
| Uninitialized variables | UB | compile error | zeroed by default |
| Use-after-free, dangling pointers | possible | impossible in safe code | possible |
| Data races | possible | prevented by the compiler (Send/Sync) | possible |
| Memory-safety data | Android: memory-safety share of vulns fell from 76% to <20% as code moved to Rust (1.4) | — | no data |
| Public GitHub repos | 7,461,859 | 1,592,647 | 9,303 (1.5) |
| Packages | no single manager; vcpkg 2,938 ports, used by 11% of devs (1.5) | crates.io: 407,642 crates, 625.8 bn downloads | no package manager by design; `core` + `vendor` |
| Stability | ISO standard every 3 years, backward compatible | stable since 1.0 (2015), compatible within editions | pre-1.0; monthly `dev-YYYY-MM`, 100+ builds |
| Shipped games | most engines incl. Unreal (28% of 2024 Steam releases, 2.2) | no exact data (2.2) | ~19 Steam pages on the official list, ~11 released (1.5) |
| AI-chat code quality | high (lots of data), but UB in generated code passes silently | good; the compiler catches agent mistakes | low: very little public code (1.6) |
| Stack Overflow 2025 "admired" | — | 72%, #1 | not found in sources |

### 1.2 Runtime speed

**C++ vs Rust** — [Benchmarks Game, Rust vs C++ g++](https://benchmarksgame-team.pages.debian.net/benchmarksgame/fastest/rust-gpp.html) (v25.03), best time per side, seconds:

| Test | C++ g++ | Rust | Gap |
|---|---|---|---|
| fannkuch-redux | 3.33 | 3.81 | C++ ~13% faster |
| n-body | 2.15 | 2.19 | ~2%, parity |
| spectral-norm | 0.72 | 0.72 | parity |
| mandelbrot | 0.89 | 0.95 | C++ ~6% faster |
| fasta | 0.78 | 0.78 | parity |

Others agree: JetBrains (Dec 2025) — each language wins some measures, gap usually < 10% ([JetBrains](https://blog.jetbrains.com/rust/2025/12/16/rust-vs-cpp-comparison-for-2026/)); academic comparison — Rust broadly on par with C++ ([arXiv 2209.09127](https://arxiv.org/pdf/2209.09127.pdf)).

**Odin** isn't in the Benchmarks Game and no independent comparison was found — only a [forum thread](https://forum.odin-lang.org/t/is-it-true-that-odin-cant-be-as-fast-as-zig-rust-because-all-llvm-optimizations-arent-possible/221) with opinions. It compiles via LLVM, so the same class is expected, not measured.

**Conclusion:** runtime speed doesn't pick the language. Algorithms, parallelism and data layout (REQ-OPT) matter more.

### 1.3 Compile and iteration speed

[nordlow/compiler-benchmark](https://github.com/nordlow/compiler-benchmark) — AMD Ryzen AI 7 350, Arch Linux, 2026-09; generated code, full build, µs per function (lower is better):

| Compiler | Non-generic | Generic |
|---|---|---|
| C++ (clang++ 23.1.1) | 84 | 112 |
| Odin (dev-2026-10) | 105 | 99 |
| Rust (rustc 1.100 nightly) | 184 | 190 |
| C++ (g++ 15.3 / 16.2) | 461 / 483 | 487 / 548 |

Caveats: synthetic code has no dependencies (in a real Bevy project, hundreds of crates and linking dominate). Benchmarks Game "make" column for small programs: Rust ~10–13 s, g++ ~3–5 s.

**Hot reload:**
- **C++:** Live++ (commercial), Unreal Live Coding — mature.
- **Rust:** `subsecond` by Dioxus (3.9 M downloads, 0.8.0-alpha) — experimental per its docs; Bevy has a `bevy/hotpatching` flag and community wrappers; sources disagree on how built-in it is ([subsecond](https://docs.rs/subsecond/0.7.10/src/subsecond/lib.rs.html), [bevy_hotpatching_experiments](https://docs.rs/crate/bevy_hotpatching_experiments/latest), [EuroRust 2025 workshop](https://vleue.github.io/bevy_workshop-eurorust-2025/0-intro/hot-patching.html)).
- **Odin:** game-code DLL reload; popular template [odin-raylib-hot-reload-game-template](https://github.com/karl-zylinski/odin-raylib-hot-reload-game-template) — 639 stars.

**Conclusion:** iteration: Odin ≥ C++ (clang) > Rust. This is Rust's main cost (see LogLog in 2.3).

### 1.4 Reliability and determinism (K1)

**Memory safety — Google's Android data:** memory-safety share of vulnerabilities ~76% (2019) → 24% (2024) ([SecurityWeek](https://www.securityweek.com/google-sees-drop-in-memory-safety-bugs-in-android-as-code-matures/amp/)) → < 20% (2025); memory-safety vulnerability density in Rust code ~1000× lower than in C/C++ ([Google, 2025](https://blog.google/security/rust-in-android-move-fast-fix-things/)). Google's own metrics, not independently verified.
For us, a memory bug in a lockstep simulation is a desync that surfaces on turn 200 for one player out of six.

| Desync source | C++ | Rust | Odin |
|---|---|---|---|
| Uninitialized memory | UB (as in Civ 5) | doesn't compile | zeroed |
| Use-after-free, dangling refs | possible | doesn't compile (safe) | possible |
| Data race in parallel AI | possible | doesn't compile (Send/Sync) | possible |
| Out-of-bounds | UB without checks | panic (checked) | checked by default, can be disabled |
| Hash table iteration order | unspecified | unspecified (random seed) | unspecified |
| Float FMA contraction | g++ defaults to `-ffp-contract=fast` in GNU mode; fusion can depend on inlining ([GCC, 2026-10](https://gcc.gnu.org/pipermail/gcc/2026-October/249010.html), [write-up](https://kristerw.github.io/2021/11/09/fp-contract)); clang `on`, within one expression only ([LLVM](https://discourse.llvm.org/t/fp-contraction-fma-on-by-default/64975)) | explicit `mul_add`; an intrinsic with nondeterministic fusion exists ([docs](https://doc.rust-lang.org/nightly/core/intrinsics/fn.fmuladd.html)); default behavior not verified | not verified |

Float is banned in our simulation (REQ-DET-01), so the last row affects only the client. Hash tables need the same discipline in all three: ordered containers in state.
**Conclusion:** Rust closes three of six desync sources at compile time; Odin one; C++ none.

### 1.5 Ecosystem and maturity (K5)

**GitHub repos by language** (Search API, 2026-12-13):

| | Total | Active (push in 12 mo) | Created 2025 | topic:game | topic:gamedev |
|---|---|---|---|---|---|
| C++ | 7,461,859 | 1,635,182 | 1,069,525 | 8,122 | 1,970 |
| Rust | 1,592,647 | 743,032 | 243,291 | 2,395 | 1,101 |
| Zig | 42,686 | 21,371 | 10,582 | 76 | 108 |
| Odin | 9,303 | 5,129 | 2,415 | 38 | 58 |

C++ : Rust : Odin by repo count ≈ **800 : 170 : 1**.

**Packages:**
- **Rust:** crates.io — 407,642 crates, 625.8 bn downloads. Everything we need exists (§3–6).
- **C++:** no single manager; vcpkg has 2,938 ports. [JetBrains State of C++ 2025](https://lp.jetbrains.com/the-state-of-cpp-2025/) (~1,800 devs): system package managers 35–36%, vcpkg 11%, Conan 6%. Dependencies and CMake are a constant time tax.
- **Odin:** no package manager by design; `core` + `vendor` bindings (raylib, SDL, Vulkan, …). Protocol, serialization and snapshots would be ours to write.

**Community and stability:** contributors (GitHub API, incl. anonymous): rust-lang/rust ~9,126, odin-lang/Odin ~783. Odin ships only `dev-YYYY-MM` builds (100+, latest dev-2026-12 on 2026-12-01), no 1.0. Rust stable since 2015, breaking changes only via editions. C++ ISO standard every 3 years.

**Shipped products:** C++ — Unreal and Godot are written in it. Odin — [odin-lang.org/games](https://odin-lang.org/games/) lists 19 games with Steam pages, ~11 released (Zombies Aren't Real, Cosmo Piercers, …); the [showcase](https://odin-lang.org/) has JangaFX VFX tools (EmberGen, LiquiGen, IlluGen). Rust — no Steam count found.

### 1.6 Working with AI assistants (K7)
- Models write noticeably worse code in low-resource languages: survey [arXiv 2410.03981](https://arxiv.org/html/2410.03981v3) — high-resource languages consistently win on MultiPL-E; some papers even class Rust as low-resource and C++ as high-resource ([arXiv 2508.19268](https://arxiv.org/pdf/2508.19268)).
- **Odin** isn't in these benchmarks at all; ~170× less public code than Rust (1.5) → expect invented APIs. Inference from indirect data, not measured.
- **C++:** most data, but a memory bug in generated code compiles and shows up later — for us as a desync.
- **Rust:** less code than C++, but the strict compiler returns concrete errors to the agent — a fast "generate → compiler fixes" loop without silent bugs.

### 1.7 Score (1–5, judgment based on the metrics above)

| Criterion (weight) | C++ | Rust | Odin |
|---|---|---|---|
| K1 determinism / reliability (×3) | 2 | 5 | 3 |
| K3 iteration (×2) | 3 | 2 | 5 |
| K4 runtime speed (×2) | 5 | 5 | 5 (unmeasured) |
| K5 ecosystem and maturity (×2) | 4 | 4 | 1 |
| K7 AI chats (×2) | 3 | 4 | 1 |
| **Weighted sum** | **36** | **45** | **33** |

### 1.8 Conclusion
**Rust** (D-002): the only one that closes the main desync causes at compile time (REQ-NET-01); mature crates for netcode, serialization, parallelism; better with AI chats than Odin and safer than C++. Main cost is compile/iteration speed; mitigations: small engine-free `crates/core`, hot-reloaded balance data, `bevy/dynamic_linking` and per-profile `opt-level` in dev, subsecond hot-patching once stable.
Would choose differently: **C++** for Unreal/Godot C++ APIs or a strong C++ team; **Odin** for a solo hand-made project where gameplay iteration speed dominates.

Not in the data: an independent Odin runtime benchmark; default FMA contraction behavior in Rust/Odin; a direct measurement of model code quality in Odin; Rust game count on Steam.

---

## 2. Engine / client

### 2.1 Metrics

| Candidate | GitHub stars | crates.io downloads (total / 90 days) | Version | Last push |
|---|---|---|---|---|
| Godot 4 (C++, GDScript/C#) | **122,021** | — | stable 4.x | 2026-12-11 |
| godot-rust / gdext | 5,489 | 868,021 / 418,854 | 0.5.6 (pre-1.0) | 2026-12-10 |
| **Bevy** (Rust, ECS) | **50,390** | 9,850,299 / 2,499,993 | 0.20.1 (pre-1.0) | 2026-12-12 |
| bevy_egui | 1,449 | 3,224,141 / 690,739 | 0.43.2 | 2026-12-11 |
| egui | 32,800 | 36,441,788 / 12,886,849 | 0.38.0 | 2026-12-11 |
| macroquad | 4,769 | 2,203,445 / 462,819 | 0.4.16 | 2026-08-18 |
| Fyrox (with editor) | 9,770 | 80,802 / 8,398 | 1.0.1 | 2026-12-12 |
| raylib (C) / raylib-rs | 35,975 / 361 | 350,887 / 49,005 | 6.0.0 | — |

### 2.2 Engine share on Steam (released games)
- VGI, 2024 releases, 13,000+ games: Unity 51%, Unreal 28%, **Godot 5%**, GameMaker 4% ([VGI report](https://vginsights.com/assets/reports/The_Big_Game_Engines_Report_of_2025.pdf), [discussion](https://discussions.unity.com/t/game-engines-report-2025-video-game-insights-steam-only/1681939)).
- GameDiscoverCo, 2025: **Godot 7.1%** of releases (0.9% in 2020), Unity 49.4% ([GameDiscoverCo](https://newsletter.gamediscover.co/p/hows-pc-game-engine-usage-changing)); 819 Godot games in 2024, 1,229 in 2025.
- **Bevy:** no Steam count found; SteamDB detects engines by file names ([steamdb.info/tech](https://steamdb.info/tech)). Negligible but unknown.

### 2.3 Risks
- **Bevy breaks its API every release.** 0.17 shipped 2025-09-30, 161 days after 0.16 ([0.17 release](https://bevy.org/news/bevy-0-17/)); 0.20.1 by 2026-10-28 → ~4 major releases a year, each with a migration guide ([0.16→0.17](https://bevy.org/learn/migration-guides/0-16-to-0-17/), …). Mitigation: pin the version, upgrade rarely; `core` doesn't depend on Bevy.
- **Iteration in Rust.** LogLog Games (2 people, 100k+ lines of Rust, 3 years) left Rust gamedev for Unity: iteration speed over maintainability, no hot reload, small design changes forcing big refactors ([post](https://loglog.games/blog/leaving-rust-gamedev/), [r/rust thread](https://redlib.hackliberty.org/r/rust/comments/1cdqdsi/lessons_learned_after_3_years_of_fulltime_rust/l1i2sas)). Caveat: an action genre; a turn-based 4X with a deterministic core is where Rust's strictness pays off.
- **Godot + Rust** (dropped by D-005): gdext pre-1.0 (0.5.6) but active; two languages and toolchains.

### 2.4 Score (1–5, judgment)

| | K1 | K2 UI | K3 | K4 | K5 | K6 | **Overall** |
|---|---|---|---|---|---|---|---|
| **Rust core + Bevy + bevy_egui** (D-003) | 5 | 3 | 3 | 5 | 3 | 5 | **high** |
| Rust core + Godot (gdext) — *dropped, D-005* | 5 | 5 | 3 | 5 | 4 | 4 | high |
| Godot only (GDScript/C#) | 2 | 5 | 5 | 3 | 5 | 4 | medium |
| Rust + macroquad (fallback) | 5 | 2 | 4 | 5 | 2 | 5 | medium |
| C++ + raylib/SDL | 3 | 2 | 3 | 5 | 4 | 4 | medium |

"Godot only" scores low on K1: GDScript has no fixed-point types or control over float operation order. Details of the client choice: [CLIENT.md](CLIENT.md).

---

## 3. Networking

| Crate | Stars | Downloads (total / 90 d) | Purpose |
|---|---|---|---|
| quinn (QUIC) | 5,380 | 493 M / 189 M | Reliable transport; downloads inflated by HTTP/3 stacks |
| **renet** (D-006) | 968 | 239,010 / 64,850 | Game channels (reliable/unreliable) over UDP, Bevy integration |
| lightyear | 1,256 | 213,084 / 85,767 | Full replication + prediction framework for Bevy — overkill for turn-based |
| bevy_replicon | 667 | 305,136 / 112,791 | Server→client state replication — we send commands instead |
| ggrs | 710 | 165,108 / 32,132 | Rollback netcode for fighting/action games — not our case |
| matchbox | 1,163 | 111,382 / 25,085 | WebRTC P2P, only if we ever need a browser |

Command lockstep needs little from the network: renet (simpler, channels) or plain quinn. No rollback or state replication.

## 4. Serialization — ⚠ bincode is dead
- `bincode-org/bincode` is **archived** on GitHub (API `archived: true`, last push 2025-08-15); 3.0.0 on crates.io is a tombstone (README says development has ceased; `lib.rs` deliberately fails to compile); advisory RUSTSEC-2025-0141 ([README on docs.rs](https://docs.rs/crate/bincode/3.0.0/source/README.md), [users.rust-lang.org thread](https://users.rust-lang.org/t/whats-going-on-with-bincode/136942)).

| Alternative | Stars | Downloads (total / 90 d) | Last update | Note |
|---|---|---|---|---|
| **postcard** | 1,578 | 117 M / 55 M | 2026-11-29 | Stable format (1.x), serde, compact |
| bitcode | 682 | 13.6 M / 4.0 M | 2025-12-18 | Most compact, good for network |
| rkyv | 4,417 | 199 M / 43 M | 2026-08-05 | Zero-copy, more complex |
| serde (base) | 11,174 | 1.9 bn / 522 M | 2026-12-08 | — |

Decision and benchmarks: D-004, [SERIALIZATION.md](SERIALIZATION.md).

## 5. Determinism
- Industry practice: fixed-point instead of float in simulation — Frontier (Warhammer Age of Sigmar: Realms of Ruin) at GDC 2024 ([slides](https://media.gdcvault.com/gdc2024/Slides/GDC+slide+presentations/Pollard_Bradley_CrossPlatformDeterminism+2024-03-26+09.34.19.pdf)); [Cross-platform RTS synchronization and floating point indeterminism](https://gamedeveloper.com/programming/cross-platform-rts-synchronization-and-floating-point-indeterminism).

| Crate | Downloads (total / 90 d) | Role |
|---|---|---|
| `fixed` | 18.3 M / 4.0 M | Fixed-point types (`I32F32` etc.) |
| `rand_chacha` / `rand_pcg` | 1.85 bn / 335 M | Seeded reproducible RNG |
| `indexmap` (or std `BTreeMap`) | 2.1 bn | Stable iteration order instead of `HashMap` |
| `hexx` | 186,198 / 25,247 | Hex coordinates, distances, pathfinding |

- State hash: stable non-cryptographic hash over the serialized postcard snapshot.

## 6. Tools

| Tool | Metric | Purpose |
|---|---|---|
| Tracy + `tracy-client` | 17,265 stars; 15.2 M crate downloads | Frame and AI-turn profiling |
| puffin | 7.4 M downloads | Built-in profiler (has an egui window) |
| rayon | 744 M downloads | Parallel AI |
| cargo-nextest, `insta` | — | "Two simulations → same hash" tests |

## 7. Not in this analysis
- Bevy game count on Steam.
- A recent Rust-gamedev survey: [State of Rust 2025](https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/) (7,156 responses) doesn't break out gamedev in the excerpts available.
- Our own benchmark on 4X workloads (hex pathfinding, AI turn) — first `core` prototype (ROADMAP M1).

## Sources
- Benchmarks Game: https://benchmarksgame-team.pages.debian.net/benchmarksgame/fastest/rust-gpp.html
- JetBrains, Rust vs C++: https://blog.jetbrains.com/rust/2025/12/16/rust-vs-cpp-comparison-for-2026/ ; State of C++ 2025: https://lp.jetbrains.com/the-state-of-cpp-2025/
- arXiv: https://arxiv.org/pdf/2209.09127.pdf ; https://arxiv.org/html/2410.03981v3 ; https://arxiv.org/pdf/2508.19268
- Compiler benchmark: https://github.com/nordlow/compiler-benchmark
- Odin: https://forum.odin-lang.org/t/is-it-true-that-odin-cant-be-as-fast-as-zig-rust-because-all-llvm-optimizations-arent-possible/221 ; https://odin-lang.org/games/ ; https://odin-lang.org/ ; https://github.com/karl-zylinski/odin-raylib-hot-reload-game-template
- Google, Rust in Android: https://blog.google/security/rust-in-android-move-fast-fix-things/ ; https://www.securityweek.com/google-sees-drop-in-memory-safety-bugs-in-android-as-code-matures/amp/
- FMA contraction: https://gcc.gnu.org/pipermail/gcc/2026-October/249010.html ; https://kristerw.github.io/2021/11/09/fp-contract ; https://discourse.llvm.org/t/fp-contraction-fma-on-by-default/64975 ; https://doc.rust-lang.org/nightly/core/intrinsics/fn.fmuladd.html
- Rust hot reload: https://docs.rs/subsecond/0.7.10/src/subsecond/lib.rs.html ; https://docs.rs/crate/bevy_hotpatching_experiments/latest ; https://vleue.github.io/bevy_workshop-eurorust-2025/0-intro/hot-patching.html
- Stack Overflow Survey 2025: https://survey.stackoverflow.co/2025/technology/ ; State of Rust 2025: https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/
- Engines on Steam: https://vginsights.com/assets/reports/The_Big_Game_Engines_Report_of_2025.pdf ; https://newsletter.gamediscover.co/p/hows-pc-game-engine-usage-changing ; https://steamdb.info/tech
- Bevy: https://bevy.org/news/bevy-0-17/ ; https://bevy.org/learn/migration-guides/0-16-to-0-17/
- LogLog Games: https://loglog.games/blog/leaving-rust-gamedev/
- bincode: https://docs.rs/crate/bincode/3.0.0/source/README.md ; https://users.rust-lang.org/t/whats-going-on-with-bincode/136942
- Determinism: https://media.gdcvault.com/gdc2024/Slides/GDC+slide+presentations/Pollard_Bradley_CrossPlatformDeterminism+2024-03-26+09.34.19.pdf ; https://gamedeveloper.com/programming/cross-platform-rts-synchronization-and-floating-point-indeterminism
- APIs: GitHub REST (`/repos`, `/search/repositories`, `/repos/odin-lang/Odin/releases`), crates.io (`/api/v1/crates/{name}`, `/api/v1/summary`), microsoft/vcpkg `ports/` tree — taken 2026-12-13
