# Capture context

Read this before changing `internal/capture`, how `internal/session` fills it in, or how
`wall_time` is read.

Every upload carries a `capture_context` form field describing *how* the region was captured,
so the model can say "the opening of this run is missing" instead of hedging (core#116).
`internal/capture` holds the shape; `internal/session` fills it in.

| Field | Meaning |
|---|---|
| `opener` | `present` / `absent` — is the `session_start` that began this run inside the upload? |
| `closed_by` | `superseded`, `idle_timeout`, `client_shutdown`, `size_cap` |
| `gap_before` | Seconds of idle between a carried-forward lead-in and the session it leads into. Omitted when there is no lead-in, **and when the gap cannot be measured** |
| `event_count`, `span_s` | What the Client counted over the region it uploaded |

**The enums are a contract with `core/internal/capture`.** Core validates every value and
rejects the whole upload on anything off-enum, non-integer, partial, or unknown — so a value
added here without the matching Core change fails every upload that sends it.

Sending no capture context at all is always valid: Core leaves the block out entirely. That
is what a queue item enqueued before the field existed does.

## Reading `wall_time`

**`wall_time` is whatever the mod chose to put there.** The capture layer is open, so the
field arrives in whatever shape a given author could reach from their modding API. The spec
asks for an ISO 8601 UTC instant, but that is guidance to mod authors, **not a guarantee to
this code** — treat any strict reading of it as a bug waiting to happen.

`internal/session/wallclock.go` is the single place that interprets it, on one rule:
**parse generously, interpret narrowly.**

- Accept as many shapes as can be recognized without guessing — separator, precision, and
  timezone all vary, and none of that changes what a difference means. Add layouts freely.
- Use only *differences* between two readings, never an absolute value, so an unknown origin
  or unstated timezone costs nothing.
- Never subtract readings that are not evidently the same kind. A calendar instant and a bare
  counter differ by ~9 orders of magnitude; subtracting them yields a confident, meaningless
  number.
- When anything is unclear, **report no measurement.** `gap_before` is omitted rather than
  sent as `0` — zero is a reported gap the model may read as a real boundary, while absent
  says only that nothing was measured. A negative delta means a counter reset, not time
  running backwards, so it is declined rather than clamped.

**Do not add heuristics that infer meaning from magnitude** — guessing epoch-vs-counter or
seconds-vs-milliseconds from how big a number looks. That trades a visible "unknown" for an
invisible wrong answer, and an unknown is the one this field can afford.
