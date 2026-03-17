# patched_app

A repeatable workflow for extracting, patching, and repacking Electron `.asar` archives.

## Prerequisites

- Node.js >= 16
- `npx` (bundled with npm)

## Directory Conventions

| Directory    | Tracked? | Purpose                                      |
|--------------|----------|----------------------------------------------|
| `original/`  | No       | Extracted upstream archive (read-only source)|
| `work/`      | No       | Your working copy — all edits happen here    |
| `patches/`   | Yes      | Committed `.patch` files                     |
| `dist/`      | No       | Repacked `.asar` output                      |
| `docs/`      | Yes      | Step-by-step workflow guides                 |

## Workflow

1. [Extract the .asar](docs/01-extract.md)
2. [Copy to work directory](docs/02-copy-to-work.md)
3. [Create a patch](docs/03-create-patch.md)
4. [Apply a patch](docs/04-apply-patch.md)
5. [Repack the .asar](docs/05-pack.md)

## Patch Naming Convention

```
patches/NNN-short-description.patch
```

Example: `patches/001-disable-telemetry.patch`
