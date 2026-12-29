# Headless mode

Read this before changing the tray, the `headless` build tag, the keychain on Linux, or
anything the Steam Deck runs. The deployment runbook is `steam-deck.md`.

`--headless` runs the daemon with no tray, for a host with no display or
StatusNotifier host: SteamOS Gaming Mode, a systemd user service, a container.
Deployment runbook in `steam-deck.md`; the unit is in `packaging/systemd/`.

It is not cosmetic. `getlantern/systray`'s Linux backend is cgo GTK3, and
`gtk_init` **exits the process** on "cannot open display" — so without the flag
the daemon dies at `tray.Run()` before it has watched anything, and a unit with
`Restart=on-failure` crash-loops.

**The flag is not enough on SteamOS.** `libgtk-3` and `libayatana-appindicator3`
are linked into the binary whether or not a tray is drawn, and SteamOS ships
neither, so the loader kills it before `main`. `make build-linux-headless`
(`-tags headless`, `CGO_ENABLED=0`) drops `systray` and `sqweek/dialog` and
produces a static binary — that is what runs on a Deck, and CI asserts it stays
static. The tag files are `internal/tray/tray_gui.go` / `tray_nogui.go` and
`cmd/ludotrace/addgame_gui.go` / `addgame_headless.go`; `tray.go` and `main.go`
must stay compilable with the tag on.

A headless build pins headless mode on regardless of flags
(`cmd/ludotrace/mode_headless.go`), and takes a **different auto-update manifest
key** (`linux/amd64-headless`, via `internal/updater/variant*.go`) so it can
never download the GTK-linked binary over itself.

Sign In and Add Game are tray actions, so the headless build exposes `--sign-in`
and `--sign-out` one-shots instead; on a Deck there is no tray build that runs at
all, so those are the only way to authenticate.

`tray.RunHeadless` takes `Run`'s place as main's blocking call. It drains the
same channels the systray event loop would: `stateCh` is buffered 8, so with no
consumer the ninth `SetState` would block the upload worker permanently.
Anything added to the tray's event loop needs a counterpart there — and
anything that is a *menu action* (Sign In, Add Game, Retry Now) has no headless
path at all, so the user must do it from a desktop session first.

**On Linux the token has no on-disk fallback.** `internal/keychain` falls back to
an encrypted file on Windows only (DPAPI, so the OS holds the key); on Linux it
deliberately refuses to write a plaintext token, so the token lives solely in the
keyring providing `org.freedesktop.secrets`. A host without one still captures
and queues, but cannot upload.

The two failures differ, and only one is quiet: a reachable-but-empty keyring
returns `ErrNotSignedIn` and the upload worker parks on `waitForSignIn`, while an
unreachable or locked one returns an unclassified error and retries every 5s,
logging each time. The second is the Steam Deck case — SteamOS has a provider
(`ksecretd`, D-Bus activated) but auto-login leaves the wallet locked, so it must
be given a blank password. See `steam-deck.md` step 1.

`go-keyring` stores under attributes `service=ludotrace`, `username=opaque_token`
— that is the `secret-tool lookup` form, and it does not match the `account`
constant name in `keychain.go`.
