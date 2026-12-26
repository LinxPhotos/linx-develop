# Agent notes — LinxPhotos/linx-develop

## What this is

**LinxDevelop** — desktop RAW developer and catalog in the spirit of Capture One Pro, rebuilt for non-blocking batch work and per-image undo. D runtime + Avalonia via `avalonia-d`.

## Org placement

**LinxPhotos** — sibling to `capture-one-linx-sync`, `InstaLay`, `photo-service`. Docs hub: `LinxPhotos/docs` (https://docs.linx.photos/).

## Hive layout

```
$CODE_ROOT/github.com/LinxPhotos/linx-develop   # this app
$CODE_ROOT/github.com/dlang-supplemental/avalonia-d
$CODE_ROOT/github.com/dlang-supplemental/tgc   # thread-local GC (tgc)
```

GC: app links `tgc` with `Tgc_default` (per-thread heaps, no global STW during local collect). Override with `--DRT-gcopt=gc:conservative` for A/B tests.

## Run

```powershell
# Build avalonia-d host once if needed:
# pwsh $CODE_ROOT/github.com/dlang-supplemental/avalonia-d/tools/build-host.ps1
dub run
dub test
```

Local paths and secrets: `linx-develop.sdl` (gitignored). Machine facts: `$CODE_ROOT/MEMORIES.md` only.

## Architecture (today)

- `linx.develop.core` — catalog, processing queue, per-item undo, adjustment IR
- `linx.develop.ui` — Avalonia views (thumbnail queue overlay, develop module shell)
- `linx.develop.app` — composition root

Feature checklist: [`FEATURES.adoc`](FEATURES.adoc).