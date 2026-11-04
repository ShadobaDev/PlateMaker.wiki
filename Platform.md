# Platform, dependencies and distribution

Supported targets and toolchains, the third-party code the library links, and how it is packaged and
shipped.

---

## Cross-Platform Targets

| Platform | Status | Notes |
|---|---|---|
| Windows 10/11 | Primary | Developer's main OS |
| Linux | Supported | GCC; the system's libvips through pkg-config; built and released by CI |
| macOS | Not built | The CMake names a `.dylib`, but nothing builds or tests it |
| iOS (iPad) | Not planned | Web app approach preferred (see [[Roadmap]]) |

**No platform-specific code** in `libplatemaker`. Platform differences isolated to CMake configuration.

---

## Development Environment

- **IDE:** VS Code with CMake Tools, C/C++, Remote-WSL extensions
- **AI assistant:** Claude Code (VS Code extension) with Anthropic API key
- **Windows build:** MSVC, CMake presets `msvc-debug` / `msvc-release`; MinGW via `mingw-debug` / `mingw-release`
- **Linux build:** GCC in WSL2, CMake presets `linux-debug` / `linux-release` (same source tree, same `C:\` path)
- **Packages:** the workflow presets `dist-{mingw,msvc,linux}-release` build and pack what CI releases (they run no tests)
- **Source location:** Windows filesystem (`C:\`), NOT inside WSL `/home/` — required for Remote-WSL to share files correctly

---

## Third-Party Dependencies

| Library | Version | Licence | Purpose |
|---|---|---|---|
| libvips | ≥ 8.15 | LGPL v2.1 | Image loading, scaling (Lanczos3), saving. 8.15 floor: `ImageIO::encode` uses `VIPS_FOREIGN_KEEP_ICC`. Windows fetches and bundles the prebuilt 8.18 web build; Linux uses system libvips (Ubuntu 24.04+). |
| minipsd-vips | 0.4 | MIT | libvips plugin writing the PSD templates (`psdsave_layers`); fetched as its release zip, checked by hash |
| nlohmann/json | 3.x | MIT | Workspace JSON serialisation; a system install is reused, otherwise the pinned release is fetched |
| CMake | 3.25+ | BSD | Build system; fetches the dependencies above (FetchContent) |

**libplatemaker LGPL note:** `libplatemaker` itself is LGPL 3.0. Dynamic linking required — end users must be able to relink against a modified version. Distribute as `platemaker.dll` / `libplatemaker.so`. LGPL permits monetisation (donations) as long as the library remains dynamically linked and unmodified.

---

## Distribution

### CLI binary

| Platform | Format | Notes |
|---|---|---|
| Windows (MinGW, MSVC) | ZIP | `bin/platemaker-cli.exe` + the library + the libvips DLLs |
| Linux | tarball | `bin/platemaker-cli` + `libplatemaker.so` |

### libplatemaker dev package

Published as a GitHub Release asset alongside the CLI. The Qt GUI project fetches and unpacks it to consume `find_package(platemaker CONFIG REQUIRED)`.

| Platform | Format | Contents |
|---|---|---|
| Windows (MSVC) | ZIP | `bin/platemaker.dll`, `lib/platemaker.lib`, `lib/cmake/platemaker/`, `include/` |
| Windows (MinGW) | ZIP | `bin/libplatemaker.dll`, `lib/libplatemaker.dll.a`, `lib/cmake/platemaker/`, `include/` |
| Linux | tarball | `lib/libplatemaker.so`, `lib/cmake/platemaker/`, `include/` |

**GitHub Actions** builds all artefacts on every pushed version tag, a bare `x.y.z` without a `v` (the
GUI downloads its lib by that name):

```
git tag 0.6.0 && git push origin 0.6.0
  → builds Windows (MinGW + MSVC) + Linux in parallel, with a build-provenance attestation
  → creates the Release, its notes the version's section of docs/CHANGELOG.md
  → attaches the CLI and dev package archives with their .sha256, then scans them on VirusTotal
```

The how-to is `docs/GITHUB-RELEASE.md` in the library repository.

---

---

**See also:** [[Home]] &middot; [[Workspace]] &middot; [[Project]] &middot; [[Render]] &middot; [[Preview]] &middot; [[Canvas-Profiles]] &middot; [[Processing-Steps]] &middot; [[Components]] &middot; [[CLI]] &middot; [[Platform]] &middot; [[Roadmap]] &middot; [[Diagrams]]
