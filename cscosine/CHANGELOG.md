# Changelog of the cscosine fork of magic_enum

## v0.10.0-cs.1 (to tag once third_party_base_libs has built it)

- Upstream 0.10.0, built with the csCMake presets.
- The fixes of the tests and examples for clang-cl and MSVC 2026 dropped: upstream sets the standard through
  `CXX_STANDARD` / compile features and gives clang-cl the MSVC options (`/W4 /WX`).

## v0.9.8-cs.2 (to tag once third_party_base_libs has built it)

- Our changes as a clean stack on upstream `v0.9.8`; the build is the same as cs.1.
- Upstream's `.github/` and `.gitignore` back as they are (Actions disabled on the repository instead).
- `cscosine/README.md`, this file.

## v0.9.8-cs.1

- Upstream 0.9.8, csCMake presets; Tests and examples: clang-cl on Windows, MSVC 2026, the standard through compile features. The commit third_party_base_libs `v0.1.0-rc8` was built from (and the
  history of the fork before the clean stack).
