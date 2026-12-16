# The Nun — Reverse Engineering Workspace (v0.2.0)

A structured workspace for examining and working with **The Nun** (Moon Trilogy).

## What's included

| Directory | Purpose |
|:--|:--|
| `source/` | Extracted project source. See the directory's own documentation when available. |
| `game/` | Standalone game workspace using the original Electron runtime with the unpacked application resources in place of `app.asar`. |
| `tools/` | Utilities used during extraction and verification. |

## ASAR extraction utility

The workspace includes `extract-asar.js`, a dependency-free ASAR extractor used to produce the `source/` directory.

The extraction workflow includes **SHA-256 verification** to help verify the extracted data.

## Running the workspace

The bundled standalone workspace is launched using `The Nun Steam.exe`. It uses the original Electron runtime and the unpacked application resources under `resources/app/` in place of `app.asar`.

## Notes

- This repository is organized as a research and development workspace.
- The `source/`, `game/`, and `tools/` directories serve different purposes; consult files within each directory for their own details.
- The extraction utility is described here at a high level; inspect its source for implementation details.

---

**BuddhaCowala** · Decompile. Analyse. Understand. Liberate.
