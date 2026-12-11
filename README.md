# ChillTransfer
Gentle USB/SSD copy tool that pauses writes to prevent flash drives from overheating. Cross-platform, native UI.

## Requirements

- Go 1.26.5+ (`go.mod` pins the version; CI installs it with `go-version-file: go.mod`).
- A C compiler and graphics headers: the UI toolkit (Fyne) builds with cgo, so a
  plain `go install` is not enough on a fresh machine.
  - **Linux (Debian/Ubuntu):** `sudo apt-get install -y gcc libgl1-mesa-dev xorg-dev libwayland-dev wayland-protocols libxkbcommon-dev`
    (xorg-dev alone misses the Wayland headers on 24.04 — same list CI uses).
  - **macOS:** `xcode-select --install`.
  - **Windows:** MinGW-w64 gcc, e.g. `winget install MSYS2.MSYS2`, then
    `pacman -S mingw-w64-ucrt-x86_64-gcc` in the MSYS2 shell and add
    `C:\msys64\ucrt64\bin` to `PATH` (restart the terminal, `gcc --version` must work).

## Build

```sh
go build -o bin/chilltransfer ./cmd/chilltransfer
```

Windows (hide the console window of a GUI app):

```bat
go build -ldflags -H=windowsgui -o bin\chilltransfer.exe .\cmd\chilltransfer
```

## Run

```sh
./bin/chilltransfer           # windows: bin\chilltransfer.exe
go run ./cmd/chilltransfer    # dev: build + launch in one step
```

The binary is self-contained (no installer); device profiles are written to
`<user config dir>/chilltransfer/profiles.json` — override with
`CHILLTRANSFER_CONFIG_DIR`.

## Checks

```sh
go vet ./...
go test -p 1 ./...   # -p 1: GUI tests spawn copy goroutines and starve on parallel runners
```
