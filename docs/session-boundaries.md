# Session boundaries

How the Client turns the append-only events file into uploaded sessions. Read this before
changing anything in `internal/watcher`, `internal/session` or `internal/queue`.

The mod writes one append-only events file per game. Watch it for WRITE events and extract
complete sessions.

- **WRITE, not CREATE** — the file is long-lived and append-only.
- **Debounce 2s** — coalesce burst writes so a partial line is never read.
- **`session_start` is the only structural boundary.** A new one closes the previous session
  and flushes it.
- **`session_end` is NOT a boundary** — it is opaque payload buffered into the current
  session. Games emit it on wildly different cadences (Fallout 4 writes one per *save*, so
  one play session contains many), so treating it as a terminator would split or drop data
  based on a game-specific quirk. Keep this game-agnostic.
- **Inactivity flush** closes the open session when the events file has gone quiet for
  **12 minutes**. This is the generic "the player stopped" signal, and it is what closes the
  final session of a play period — including one that ended with no clean `session_end` at
  all (crash, or quit with no final save). For Fallout 4 it closes *every* session.

  `orphanThreshold` in `internal/session/session.go` is the single definition of that value —
  the PRD, the architecture spine's AD-2, and the mod scaffolding guide all quote it. Change
  it there and update those together; never add a second place that states the number.
- **Client shutdown** is the second closing boundary: an open session is extracted and
  enqueued as the Client exits, rather than left for an indefinite next launch. Extraction
  only — the upload worker is already stopping, so it goes out on the next run.

  These two are the *only* boundary signals, and deliberately so. The sharper alternative is
  observing the game process, which means enumerating the process table from a background
  tray app — outside the configured watch path, hard to state honestly in a privacy policy,
  and awkward for antivirus heuristics. Carry-forward makes the extra precision unnecessary.
- **Carry-forward.** Bytes that arrive with no session open — the region between the offset
  and the first `session_start` — **are not a session and never become one on their own.**
  A flush leaves them behind whenever the player resumes after it fired: their opener is
  already uploaded, so the region has none.

  They are **held**, with the offset unmoved, and prepended to the next session as its
  lead-in. Holding is close to lossless: the bytes stay on disk and nothing depends on the
  Client surviving. Never upload a held fragment on its own to "not lose it" — it is not a
  candidate for its own insight, so it would spend an inference run on something the model
  cannot place.

  A hold is released only when it **gains an opener** (a `session_start` arrives — upload it
  with the held bytes attached, in place, as one contiguous region) or when it **exceeds
  `holdCap`** (4 MiB raw), so it cannot grow without bound. No minimum-event floor and no
  age-based expiry: a flat floor cannot work, because the same two minutes may be dense or
  empty depending on the game and the Client cannot tell.
- **Sidecar offset** at `<config_dir>/offsets/<game_id>.offset`, advanced when a session is
  retired — on a 202, or on a permanent rejection whose bytes Core will never accept. It only
  ever moves forward: uploads are served newest-first, so end offsets come back out of order
  and a rewind would re-extract sessions the pipeline has already finished with. A missing
  offset restarts from byte 0.

  **The extractor is the one thing that may move the mark backward**, and only when the
  events file is shorter than the stored offset — the file was replaced, not appended to. It
  writes the reset straight to the sidecar. Nothing else can: every end offset the shorter
  file produces is below the old mark, so an unreset mark would swallow them all and each
  pass would re-upload the same sessions.
- **Missing events file** — watch the parent directory, promote to a file watch on CREATE.
- **Durable queue** — extraction enqueues; a separate worker uploads. The watcher must never
  call upload directly.
