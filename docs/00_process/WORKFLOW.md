# How we work

The project is built in parallel by several Claude chats/sessions and the user by hand. Each works on one **workstream**. These rules keep streams from stepping on each other and let anyone pick up work cold.
**Read this when writing a handoff or when unsure** — the startup path is in [../../CLAUDE.md](../../CLAUDE.md).

## 1. Workstreams
- Streams, their zones and current owners: [WORKSTREAMS.md](WORKSTREAMS.md).
- **One owner per stream at a time.** Mark yourself in "Owner now" when starting; clear it when done.
- A stream touches **only its own files** ("Zone" column). Need a change elsewhere: either a small fix noted in your handoff, or a request in the handoff's "Requests to other streams".

## 2. Start of session
See `CLAUDE.md`: your WORKSTREAMS row → latest handoff → your stream's files → DECISIONS index. Then mark yourself in WORKSTREAMS.

## 3. End of session
1. Handoff per [HANDOFF_TEMPLATE.md](HANDOFF_TEMPLATE.md) → `handoffs/YYYY-MM-DD_<stream>_<topic>.md`, **≤ ~40 lines**. Handoffs are **local only** (gitignored): never `git add -f` them.
2. Update your zone's docs (mechanic → GAME_DESIGN, number → BALANCE, decision → DECISIONS).
3. WORKSTREAMS: one-line status, link to the handoff, clear "Owner now".
4. If shared things changed (protocol, state format, requirements, folder layout) — say so under "Breaking changes".

## 4. Documentation rules
- **English.** Short and factual; tables over prose.
- **Header in every doc:** owner (stream), status (`template` / `draft` / `current` / `obsolete`), update date.
- **One topic — one doc.** Link, don't duplicate. Over ~400 lines → split into a subfolder.
- **Mark reference material** ("reference — search, don't read at start") so agents don't load it by default.
- **Source of truth:**
  - requirements and targets → `01_product/REQUIREMENTS.md`
  - decisions → `00_process/DECISIONS.md` (add on top + index row; never rewrite old ones — mark "superseded by D-xxx")
  - mechanics → `02_design/GAME_DESIGN.md`, numbers → `02_design/BALANCE.md`
  - code structure → `03_tech/ARCHITECTURE.md`; versions/APIs → `03_tech/DEPENDENCIES.md`
  - assets → `04_art/ASSETS.md`
- **IDs:** requirements `REQ-…`, decisions `D-…`, playtests `PT-…`. Use them in commits and handoffs.
- Absolute dates (`2026-12-13`), never "yesterday".

## 5. Decisions
- Small (inside your zone, easy to revert): decide yourself, note it in the handoff.
- Big (affects other streams, requirements, stack, data format/protocol): DECISIONS.md entry with status `proposed`; only the user sets `accepted`.

## 6. Code
- Branch per stream/task: `<stream>/<short>` (e.g. `net/reconnect`).
- Commit messages reference IDs: `net: reconnect via snapshot (REQ-NET-03)`.
- Don't merge to `main` with failing determinism tests or benchmarks.
- No attribution lines in commits or PRs.
