# AGENTS.md

## Project

Go library providing a reusable frontend for DTCP-IP recorders: DLNA discovery,
ContentDirectory browsing, and streaming/decryption of a recording as a decoded
MPEG-2 TS byte stream. Extracted from the `AquoPlay` application; the package
name is `recorder` even though the module is `libaquo`.

- Module: `github.com/Thlon157-YuiChan/libaquo`
- Package: `recorder`
- Go: 1.27 (go.mod declares 1.27.4)
- License: LGPL-3.0 (see LICENSE)
- Dependencies: `github.com/huin/goupnp`, `github.com/Thlon157-YuiChan/libdtcpip` v0.1.0

## Layout

- `recorder.go` — public types (`Server`, `Folder`, `Recording`, `BrowseResult`) and
  API (`Discover`, `Browse`, `ParseServers`, `ParseBrowseResult`); legacy JSON/table
  parsers retained for compatibility.
- `dlna.go` — goupnp-based SSDP discovery and recursive ContentDirectory browse;
  DIDL-Lite parsing.
- `stream.go` — `StartStream` / `StreamProcess` using libdtcpip; `PlayCommand`
  (deprecated), `ShellQuote`.

## Essential commands

```bash
go build ./...     # build
go vet ./...       # static analysis
go test ./...      # no test files exist yet
```

Build/test as usual; `libdtcpip` is pulled from its published module (v0.1.0),
no local checkout required.

## Architecture and data flow

- `Discover(ctx, timeoutSec)` runs SSDP via goupnp for ContentDirectory v1/v2/v3
  services and returns deduplicated `Server` entries (`Name`, `Model`, `URL` =
  device location).
- `Browse(ctx, serverURL)` creates a ContentDirectory client from the device
  location (tries v1 then v2 then v3) and recursively browses containers starting
  at root id `"0"`, paging 100 items at a time. Returns `BrowseResult`.
- DIDL-Lite parsing selects a `<res>` whose `protocolInfo` contains "dtcp" when
  present, otherwise the first `<res>`; `Encrypted` is true when the chosen res
  is DTCP. Recordings with empty parent id default to the container being browsed.
- `StartStream(ctx, serverURL, rec)` ignores `serverURL`. It loads DTCP-IP
  credentials and SRM from the default DeviceStore path
  (`~/.local/share/pydtcpip`), builds a `DTCPClient`, and streams/decrypts the
  recording into an `io.Pipe` exposed as `StreamProcess.Stdout`. Caller must
  `Close()`.
- `StreamProcess.Close()` is idempotent (`sync.Once`): cancels context, closes
  the stop channel and stdout, waits for the goroutine, then runs cleanup.

## Public API notes

- `Server.URL` is a device location URL, not a ContentDirectory service URL;
  `newCDClient` resolves the service from it.
- `Recording.Broadcast` is only populated by `ParseBrowseResult` (legacy JSON
  path); the live goupnp browse path leaves it false.
- `Folder.ChildCount` is `*int` (nil when absent).
- `ParseServers` parses the table printed by the legacy `pydtcpip discover` CLI;
  `ParseBrowseResult` parses `browse.py` JSON. Both are kept for compatibility.

## Credentials

DTCP-IP credentials are read by libdtcpip's `DeviceStore` from
`$XDG_DATA_HOME/pydtcpip/credentials.env` (default
`~/.local/share/pydtcpip/credentials.env`), or env vars
`PYDTCPIP_CERTIFICATE` / `PYDTCPIP_PRIVATE_KEY`. `StartStream` fails if these
are missing/invalid. SRM state is persisted to `srm.bin` in the same directory.

## Gotchas / non-obvious

- `libdtcpip` is consumed from its published module (v0.1.0); no local checkout
  or `replace` directive is needed.
- `StartStream`'s `serverURL` parameter is unused (`_ = serverURL`); the
  recording's `URL` field carries the stream endpoint.
- No test files exist; verify changes with `go build`/`go vet`.
- Error messages are in Japanese.
- `PlayCommand` is retained for API compatibility but always returns an error;
  use `StartStream`.
- goupnp browse is recursive and can be slow/large on big recorders; paging uses
  100 items and tracks `total`.
- ContentDirectory service version detection tries v1, then v2, then v3 by URL.

## Conventions

- UI/consumer-facing strings are Japanese (inherited from AquoPlay).
- Errors returned directly; no custom error types in this package.
- `ShellQuote` single-quotes for shell safety.
