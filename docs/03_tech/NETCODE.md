# Netcode

> **Owner:** net · **Status:** draft · **Updated:** 2026-12-13

Goal: no silent desyncs, reconnect without restarting the match. Civ 5 lessons and requirements: [BACKGROUND.md](../01_product/BACKGROUND.md), [REQUIREMENTS.md](../01_product/REQUIREMENTS.md) (REQ-NET).

## Topology (D-008)
- Authoritative host (`server`) run by one of the players; no host migration in MVP.
- Transport: `renet` 2.x + `renet_netcode` (D-006); quinn is the fallback. Connectivity without port forwarding: ZeroTier/Tailscale.

## Turn protocol (simultaneous turns)
1. Server: `TurnStart { turn, deadline }`.
2. Clients collect orders locally and send `SubmitOrders { turn, commands }` (may resend until Ready).
3. Everyone Ready or timer expires → server fixes the order set and broadcasts `TurnCommit { turn, all_commands }`. AFK/disconnected players skip the turn (D-008).
4. Every client and the server run `resolve_turn` → compute `state_hash`.
5. Client sends `TurnHash { turn, hash }`. Mismatch → desync (below).

## State hash
- Hash of the postcard snapshot of `GameState` (stable non-cryptographic hash, e.g. xxh3) — SERIALIZATION.md §5.
- For diagnostics: per-subsystem hashes (map, cities, units, players, RNG) — shows *what* diverged.

## Desync
- Client with a wrong hash: dump snapshot + commands to a file → receive the snapshot from the server → continue (REQ-NET-02).
- Both sides' dumps are compared by a tool in `tools/`.

## Reconnect / join mid-match
- Snapshot of the last turn + the current turn's commands (REQ-NET-03, REQ-LAPTOP-06 after sleep).

## Saves
- Save = snapshot + seed + data version; replay = seed + all commands.

## Versioning
- Handshake carries protocol version, hash of the `core` binary, hash of balance data. Mismatch → clear error (REQ-NET-08).

## Open questions
- Turn timer length and behavior when everyone is Ready early (GAME_DESIGN.md).
