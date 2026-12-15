# deps/ — Native dependencies (build from source)

This directory holds the **build scripts** for the app's native dependencies
(LAME, FFmpeg, iSH, Alpine rootfs, rclone). The build artifacts and the large
`deps/ish` submodule are **not committed** — build them locally.

## What is in here

- `build_lame.sh` — builds LAME 3.100 (MP3).
- `build_ffmpeg.sh` — builds FFmpeg 6.1.2 iOS frameworks (depends on LAME).
- `build_ish.sh` — builds the iSH ARM64 Linux sandbox (uses the `deps/ish` submodule).
- `prepare_alpine_rootfs.sh` — prepares the Alpine Linux rootfs for the sandbox.
- `build_rclone_ios.sh` — builds rclone as an XCFramework (backup feature).
- `build_aot.sh` — builds AOT images for iSH.

## Before building

Fetch the `deps/ish` submodule (it is a large repo; use a mirror if your network
is slow):

```bash
git submodule update --init --recursive
# or: clone https://github.com/OpenMinis/ish-arm64.git into deps/ish
```

Install build tools (Homebrew):

```bash
brew install ninja llvm libarchive pkg-config go lld
pip3 install meson
```

Then run the scripts in order (see the root `BUILDING.md` / `README.md`).
