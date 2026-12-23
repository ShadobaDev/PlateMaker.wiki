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

## Tests and Coverage

Coverage of the library (`lib/src`, `lib/include`) is measured on Linux by CI's coverage job: preset
`linux-coverage` (unoptimised, so a decision is counted on the line it is written on), then gcovr with
`--exclude-throw-branches --exclude-unreachable-branches --exclude-noncode-lines`. The last two drop what gcc
counts at a lone `}`: the cleanup an exception runs on its way out, which no test can take.

What only a failing libvips, libarchive or C library reaches is driven by `tests/lib-fault-tests/` (Linux
only): the test executable defines those functions, the library binds to them, and a test makes one fail or
return an image libvips never would.

`tests/lib-start-tests/` makes the library's first call from several threads at once, through each of its entries
into libvips. It links no libvips, as a consumer, and CTest runs each case in a process of its own.

Code no test can reach carries a `GCOVR_EXCL_LINE` or `GCOVR_EXCL_START`/`STOP` marker with its reason:

| What | Where | Why no test reaches it |
|---|---|---|
| `return` after a `switch` over every enum value | `outputFormatExtension()`, `CanvasProfile`'s field comparison | every value returns inside the `switch`; the compiler still wants a return |
| `VIPS_INIT` failing | `startVips()` | it fails only on a broken install |
| 8 identifier collisions in a row | `id_generator.cpp` | 128 random bits; only a broken random source repeats them |
| a slice with no parts | `ScaledStrip::buildSlice()` | the library's own invariant: `sliceAll()` asks only for slices inside the strip |
| a lambda's closing `};` | `processingConfigSignature()` | the exception cleanup counted at a lone brace, which `--exclude-noncode-lines` misses for `};` |
| `NLOHMANN_JSON_SERIALIZE_ENUM` | `model_json.hpp` | nlohmann's code expanded into ours; the values it maps are tested through it |

Code that cannot run at all is deleted rather than marked.

The job fails below 100% of lines or 90% of branches. Branches stop short of 100% (95.1% when the floor
was set) because of what gcc counts that no test can take, and that gcovr cannot tell from a real
decision:
- the cleanup of a temporary on an exception's way out: a `?:` of strings, a `json{...}` list, an
  aggregate built in place, a logging lambda;
- whether a `catch` matches the exception's type, and the guard of a function-local `static`;
- the `default` of a `switch` over every value of an enum, and the unordered edge of a `double ==`;
- a few states only another platform or a race reaches: a path on another drive, a file that vanishes
  between two reads.

The floor rises with coverage and is never lowered.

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
