# Orion Linux Preservation Snapshot

**Date:** 2026-11-28
**Branch:** preservation-map (forked from kagisearch/orion-linux)

---

## Repository Information

- **Repository:** dragon26-26/orion-linux
- **Fork of:** kagisearch/orion-linux
- **Tree SHA:** `3f041d912a86dc5d708afbba6d6d18f08f319f71` (Public release)
- **Version:** 0.4.3 beta

## File System Statistics

| Metric | Value |
|--------|-------|
| Total entries | 3639 |
| Files | 2504 |
| Directories | 1135 |
| Versioned blob size | 31751861 bytes |

## Architecture

- **GUI:** GTK4 / libadwaita
- **Core language:** C++20
- **Windows compatibility:** The Windows platform consumes this core (cross-platform)

## Submodules (.gitmodules)

The following 11 submodules are declared in `.gitmodules`:

1. **WebKit/WebKit** — WebKitGTK engine
2. **ianlancetaylor/libbacktrace** — Stack trace library
3. **fanf2/unifdef** — C preprocessor directive remover
4. **sqlite/sqlite** — SQLite database engine
5. **libuv/libuv** — Multi-platform asynchronous I/O library
6. **nih-at/libzip** — Library for reading, creating, and modifying ZIP archives
7. **GNOME/libsecret** (GitLab) — Secret storage service
8. **madler/zlib** — Compression library
9. **zeux/pugixml** — Lightweight XML processing library
10. **getml/reflect-cpp** — Reflection library for C++
11. **microsoft/vcpkg** — C++ package manager

> **Note:** These gitlinks do not appear materialized in the public repository. They must be treated as external dependencies to be reconstructed.

## Core Storage Architecture

The following components live in the core:

- **WebExtensions** — Extension system
- **Profiles** — User profile management
- **Storage** — Data persistence
- **Worlds** — Private and normal browsing worlds

## CI/CD Workflow

- **Visible workflow:** `.github/workflows/core-module.yml`

---

*This snapshot serves as a preservation record of the Orion Linux repository state.*
