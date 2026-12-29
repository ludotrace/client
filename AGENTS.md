# AGENTS.md — LudoTrace Client

Canonical instructions for this repo. Root `../AGENTS.md` covers the cross-repo workflow
(git, worktrees, issues/PRs, doc discipline).

## What this is

A lightweight background daemon that watches a game's append-only live events file, extracts
complete sessions, and uploads them to Core.

**It is intentionally dumb.** No UI beyond a tray icon, no LLM calls, no business logic:
watch → extract → authenticate → compress → upload → advance offset. Session boundary
detection is the only logic it owns.

`STATUS.md` records what is actually built. Read it before starting work, update it after.

## Responsibilities

- Run as a singleton background daemon, one instance per OS session
- Watch each configured game's append-only events file for WRITE events — game-agnostic
- Extract play sessions and track read position per game via a sidecar offset file
- Authenticate with Core via browser-based sign-in; store the token in the OS keychain
- Upload sessions through a durable queue, with the correct `game_id`
- Retire a session — delete the temp file, advance the offset, drop the queue entry — on a
  202 from Core, or on a rejection Core will never accept (400, too large). Never on a
  transient failure
- Surface state through a tray icon, with Add Game as the primary setup action
- Run on macOS, Windows, and Linux

## Tech stack

| | |
|---|---|
| Language | Go |
| File watching | `fsnotify` |
| HTTP | stdlib `net/http` |
| Auth | Browser sign-in via Core, loopback callback |
| Token storage | OS keychain (`zalando/go-keyring`) |
| System tray | `getlantern/systray` |
| Config | TOML in the OS config directory |

## Project structure

```
client/
├── cmd/ludotrace/    — entrypoint; wires config, auth, watcher, queue, tray
├── internal/
│   ├── config/       — TOML load + validation, env overrides, Add Game writer
│   ├── auth/         — sign-in flow, token exchange, ErrNotAuthenticated
│   ├── keychain/     — token storage
│   ├── watcher/      — fsnotify wrapper, debounce, startup trigger
│   ├── session/      — session extraction, orphan detection, sidecar offset
│   ├── queue/        — durable upload queue (queue.json)
│   ├── uploader/     — gzip + multipart POST, backoff, offset advancement
│   └── tray/         — icon, menu, state derivation, Add Game dialog
├── assets/           — tray icons
└── Makefile
```

## Auth flow

**The Client never calls Clerk directly** — Core proxies the entire flow. This is a
deliberate boundary (architecture spine AD-3): exactly two credential paths exist
system-wide, and this is the machine/headless one.

1. Check the OS keychain for a valid opaque token.
2. If absent or expired: open the system browser to Core's sign-in, start a loopback listener
   on a random port, and receive a Core-issued opaque token on the redirect. Store it in the
   keychain.
3. On each upload, exchange the opaque token for a short-lived Core-signed JWT.
4. Use that JWT as the bearer for that request only — **never cache it past its lifetime.**

## Watcher logic

Full rules and their reasons: `docs/session-boundaries.md`. Read it before changing the
watcher, session extraction or the queue.

- Watch for **WRITE, not CREATE**; debounce 2s. A missing file is watched via its parent.
- **`session_start` is the only structural boundary.** `session_end` is opaque payload, never
  a terminator — keep this game-agnostic.
- A session also closes after **12 minutes** of inactivity (`orphanThreshold` in
  `internal/session/session.go`, the single definition) and on Client shutdown. These are the
  only boundary signals; don't observe the game process.
- **Carry-forward:** bytes with no session open are held, offset unmoved, and prepended to the
  next session. Never upload a held fragment on its own.
- The sidecar offset only moves forward, except when the extractor sees the file shrink.
- Extraction enqueues; a separate worker uploads. The watcher never calls upload directly.

## Capture context

Every upload carries a `capture_context` field (`opener`, `closed_by`, `gap_before`,
`event_count`, `span_s`). **Its enums are a contract with `core/internal/capture`**: Core
rejects the whole upload on any value it doesn't know, so add a value there first.

`wall_time` is whatever the mod chose to put there: **parse generously, interpret narrowly**,
report no measurement when unsure, and never infer meaning from a number's magnitude. Both
are detailed in `docs/capture-context.md`; read it before changing either.

## Game identity

`game_id` comes from config — the `[[games]]` block whose `events_file` matches the file that
triggered the WRITE event, by exact base filename. No glob, no pattern.

**Never infer `game_id` from a filename or from JSONL content.**

## Key principles

- **Dumb by design** — no processing, no LLM calls, no business logic.
- **Trust Core.** If Core says 202, delete the file. Don't second-guess it.
- **Never lose a session.** Queue locally when offline and retry.
- **Token security** — OS keychain only. Never the config file, never plaintext.
- **Low resource footprint** — this runs in the background permanently.
- **Never add a network-layer gate** (Cloudflare Access or similar) in front of Core. A
  service token shipped inside a distributed desktop binary is not a secret, and a
  hostname-wide gate breaks sign-in and every upload.
- **Cross-platform first** — test on macOS and Windows; Linux is a bonus.

## Config file

Lives in the OS config directory (`~/.config/ludotrace/config.toml`,
`%APPDATA%\ludotrace\config.toml` on Windows):

```toml
core_url = "https://core.ludotrace.com"

[[games]]
game_id     = "fallout4"
watch_path  = "C:/Program Files (x86)/Steam/steamapps/common/Fallout 4"
events_file = "lt_fallout4_events.jsonl"
```

`watch_path` is the game's **install** folder. Both currently-known games' mods
write the events file there — Fallout 4's Papyrus mod passes a bare filename to
`Hydra:IO:File.AppendLine`, which resolves against the game root, so
`Documents/My Games/Fallout4` holds F4SE and Hydra's logs but never our events
file. See `internal/_bmad-output/specs/spec-add-game-dialog/known-games-registry.md`.

`events_file` is always recomputed from `game_id` by `config.EventsFileName`
(`lt_<game_id>_events.jsonl`) and the configured value is overwritten on load —
it is in the example for readability only. A game whose `watch_path` is missing
or is not a directory is dropped at load with a warning, so a wrong path watches
nothing rather than failing loudly.

**Never edit a real user config, queue, or offset file to test something** — it corrupts the
very state you're trying to observe. See root `AGENTS.md` § Debugging discipline.

## Environment variables

```env
LUDOTRACE_CORE_URL=http://localhost:8080   # dev override
LUDOTRACE_LOG_LEVEL=debug
QUEUE_MAX_AGE_DAYS=30   # max age before a queued session is dropped, oldest first;
                        # bounds queue growth for a chronically over-quota player
```

## Build

```bash
make build-all     # mac (amd64 + arm64), windows, linux
```

The Linux build needs `libgtk-3-dev`, `libayatana-appindicator3-dev` (systray) and
`gnome-keyring`. The ayatana package is the one to install — plain
`libappindicator3-dev` is the deprecated predecessor and is not what CI or the
Makefile use.

### Headless mode

`--headless` runs with no tray (SteamOS Gaming Mode, a systemd user service, a container).
On SteamOS only the static `make build-linux-headless` binary runs, and on Linux the token
lives only in the Secret Service keyring. Read `docs/headless.md` before changing the tray,
the `headless` tag or the Linux keychain; the runbook is `docs/steam-deck.md`.

The Windows build is `-H=windowsgui` and has no console, so it emits nothing to a terminal.
**When something doesn't work there, restoring a signal is the first task** — a fix without
one is a guess.

## Issues & PRs

GitHub, single remote (`github.com/ludotrace/client`). Issues and PRs both via `gh` — pass
`--repo ludotrace/client` when running outside a clone.

The `pre-open-source` label marks issues that must be resolved before this repo is flipped
public: `gh issue list --label pre-open-source`.
