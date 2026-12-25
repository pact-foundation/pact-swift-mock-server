# Known issues

What is broken or stale in this repository, checked on 25 December 2026. Items are grouped by
severity. Numbers stay the same when an item is fixed, because other documents refer to them.
Fixed items are listed [at the end](#fixed).

Legend: 🔴 blocker · 🟠 should fix · 🟡 tidy-up

---

## 🔴 Blockers

### 1. Root `Package.swift` does not compile

`swift package dump-package` fails outright:

```
Package.swift:9:6: error: type 'SupportedPlatform' has no member 'linux'
```

Two independent problems:

- [`Package.swift`](../Package.swift) — `platforms: [.linux]`. `SupportedPlatform` has no
  `.linux` case; Linux is implicit and cannot be declared. Any SwiftPM version will reject this.
- [`Package.swift`](../Package.swift) — the `PactSwiftMockServerLinux` target depends on
  `"PactMockServer"`, which is **not declared anywhere** in the manifest. There is no
  `systemLibrary` target, no module map, and no `Sources/PactMockServer` directory. The Swift
  sources reference it under `#if SWIFT_PACKAGE` (e.g.
  [`Sources/MockServer.swift`](../Sources/MockServer.swift)), so the module was clearly
  intended to exist at some point.

The Apple-platform build is driven entirely by `PactSwiftMockServer.xcodeproj`, so nothing in CI
or the release path touches this manifest — which is exactly why it rotted unnoticed.

**Decision needed:** is Linux support still a goal? If yes, this needs a `systemLibrary` target
plus a module map and a story for producing `libpact_ffi.a` on Linux. If no, delete the manifest
and the `#if SWIFT_PACKAGE` branches. Leaving a non-compiling manifest in the repository root is
the worst of the three options — anyone who opens the folder in Xcode or runs `swift build` hits
it first.

### 2. Pull requests are never built or tested

- [`.github/workflows/test.yml`](../.github/workflows/test.yml) triggers only on
  `workflow_dispatch` and `push` to `run-on-ci/**`. There is no `pull_request` trigger.
- [`.github/workflows/pr.yml`](../.github/workflows/pr.yml) fires on `pull_request: [closed]`
  and, if merged, **creates a GitHub release and tag**.

Net effect: a release can be cut from a PR that CI has never seen. The release-candidate branch
the `release` script creates is named `rc/<tag>`, which does not match `run-on-ci/**` either, so
the release path specifically is the one that goes untested.

**Suggested fix:** add a `pull_request` trigger to `test.yml`, and gate `pr.yml` on it.

---

## 🟠 Should fix

### 5. `configure_build_tools` misses two required tools

[`Support/Scripts/CI/configure_build_tools`](../Support/Scripts/CI/configure_build_tools)
installs `cbindgen`, `doxygen`, `xcbeautify`, `swiftlint`. Missing:

- **`cmake`** — [`build_rust_dependencies`](../Support/Scripts/CI/build_rust_dependencies)
  runs `cmake .. && cmake --build .`, and also calls `cmake --version` while logging
  the build environment. Under `set -eu` that logging call fails the script before the real build.
- **`jq`** — [`version_numbers.sh`](../Support/Scripts/CI/version_numbers.sh) pipes the
  GitHub tags API through `jq -r`. Without it, `latest_tag` returns empty and
  `generate_version_number` silently falls back to `v0.0.0`, so the next release would be
  computed as `v0.0.1` rather than a real bump.

CI happens to pass today because GitHub's macOS runners preinstall both. A fresh developer
machine following the documented setup will not, unless you install them first as
[`CONTRIBUTING.md`](../CONTRIBUTING.md) says.

`doxygen` is installed but never used anywhere in the repository — safe to drop.

### 7. `Resources/libpact_ffi.md` describes a build that no longer exists

[`Resources/libpact_ffi.md`](../Resources/libpact_ffi.md) says to commit **x86_64 slices only**
because of GitHub's 100 MB file limit, and closes with "Once the CI runners move to M1 machines,
we might reconsider and replace with arm64 slices."

Current reality: the build produces **arm64 only** (three targets, no x86_64 anywhere in
[`rust_config.sh`](../Support/Scripts/Config/rust_config.sh)), the binaries are
gitignored rather than committed ([`.gitignore`](../.gitignore) — `Resources/**/*.a`), and CI
already runs on Apple Silicon. Its title also names the wrong library
(`libpact_mock_server.a` → `libpact_ffi.a`), and it points at `./Support/build_rust_dependencies`,
which has since moved to `./Support/Scripts/CI/build_rust_dependencies`.

This file is the most misleading document in the repository right now. Rewrite or delete it —
its useful content (the required folder layout) belongs in the new build docs.

### 8. `lint_project` references the wrong filename

[`Support/Scripts/BuildPhase/lint_project`](../Support/Scripts/BuildPhase/lint_project)
invokes `"${SCRIPT_DIR}/SwiftLint"`; the file on disk is `swiftlint` (lowercase). This works only
because macOS APFS is case-insensitive by default. It breaks on a case-sensitive volume — which
some developers do use for exactly this class of bug, and which Linux CI would hit.

The script is wired into all three framework targets as a build phase.

Secondary: the same line logs `$PROJECT_NAME`, which Xcode injects into build phases but which is
unset when the script is run by hand — under `set -eu` that is an immediate failure.

---

## 🟡 Tidy-up

### 10. Duplicated assignment in `build_xcframework`

[`Support/Scripts/CI/build_xcframework`](../Support/Scripts/CI/build_xcframework) —
`XCFRAMEWORK_VERSION="$1"` appears twice in a row. Harmless, but it is the kind of thing that
makes a reader wonder what they are missing.

### 11. Unused config value

[`Support/Scripts/Config/config.sh`](../Support/Scripts/Config/config.sh) —
`XCFRAMEWORK_LOCATION="Framework"` is referenced nowhere in the repository.

### 12. Empty tracked file: `swiftlint.txt`

[`swiftlint.txt`](../swiftlint.txt) is 0 bytes and tracked in git. Presumably an old lint-output
artefact. Note that `.gitignore` already excludes `*.xcfilelist` and `.xcfilelist` for the same
reason; this one predates that.

### 14. Release tags may contain spaces

`release -d "some description"` produces a tag like `v1.2.3 - some description`
([`version_numbers.sh`](../Support/Scripts/CI/version_numbers.sh)). Git permits it, and
the `release` script compensates by substituting `_` when deriving the branch name, but the tag itself,
the release title, and the `.zip` filename all carry the spaces. Recommend dropping `-d`, or
slugifying the description.

### 15. `check_xcode` version comparison is inverted-by-design

[`Support/Scripts/utils.sh`](../Support/Scripts/utils.sh) —
`__check_xcode_version_number` returns `1` (shell failure) when the version **is** acceptable,
because it returns the arithmetic value of a boolean expression. `check_xcode` then relies on that
inversion in its `elif`. The logic is correct, but it reads as a bug and will be "fixed" into a
real bug by the next person. Worth a comment at minimum, or an explicit `if ... then return 0`.

Related: `MIN_XCODE_VERSION="16.1"` and `XCODE_VERSION_MIN_SUGGESTED="16.1"` in
[`config.sh`](../Support/Scripts/Config/config.sh) are duplicates of each other, and only
the *major* component of `XCODE_VERSION_MIN_SUGGESTED` is ever compared — so in practice any
Xcode 16.x passes, and 17.x passes trivially.

---

## 🟠 Release script: stash handling

The `release` script uses **the git stash as a variable**. `stash_changelog` pushes the generated
`CHANGELOG.md`, `stash_apply` immediately restores it, and the entry is then deliberately left in
the stash list so that `cleanup()` can re-apply it after `git checkout --force` has discarded the
working tree. Everything below follows from that one design choice.

### 16.2 The stash index is hardcoded and never verified

`stash_changelog` pushes, then `stash_apply 0` and later `cleanup()`'s `stash_apply 0`
([`release`](../Support/Scripts/release)) both assume the script's own stash is still at
index `0`. Nothing verifies that. Anything that stashes concurrently — a second terminal, a git
GUI, Xcode's source-control integration — shifts the index, and the script will then apply an
unrelated stash on top of the release and commit the result.

**Suggested fix:** capture the ref by SHA immediately after pushing and use that everywhere:

```bash
git stash push -m "..." -- "$CHANGE_LOG"
STASH_SHA=$(git rev-parse "stash@{0}")   # capture once
...
git stash apply "$STASH_SHA"             # index-independent
```

### 16.3 Stashes accumulate without bound

`git stash apply` intentionally does not drop the entry. Undoing an unfinished run drops it, but a
completed release doesn't, so each release leaves one stash behind permanently.

**Suggested fix:** `git stash drop` the captured SHA once `cleanup()` has consumed it.

### 16.4 The stash is the wrong mechanism for this

The push/apply pair is a no-op in isolation — it stashes content and immediately puts it back. Its
only purpose is to survive the `git checkout --force` in `cleanup()`. That intent is documented
nowhere in the script, which is why the pair reads as dead code.

**Suggested fix:** write the generated changelog to a file outside the work tree (`.tmp/`, already
gitignored) and copy it back in `cleanup()`. No stash, no index, no accumulation, and the failure
mode becomes a missing file rather than a silently wrong `git apply`.

### 16.5 `cleanup()` commits indiscriminately, then destroys untracked state

[`release`](../Support/Scripts/release) runs, in order:

```bash
stash_apply 0
git add . && git commit -m "Update CHANGELOG.md and submodules for $VERSION_TAG release"
git clean -fdx
```

Three problems:

- **`git add .` stages everything**, not just the changelog and submodule ref. Any unrelated
  untracked or modified file in the tree at that moment gets committed straight onto `main`.
- **`git clean -fdx`** — note the `-x`, which ignores `.gitignore`. This deletes
  `Resources/**/*.a` (forcing a full Rust rebuild on the next run, ~1 hour) and `.build/`. It runs
  unconditionally at the end of every release, including a successful one.
- **This commit is not signed.** The other three release commits use `-S`; this one does not. If the
  repository ever requires signed commits on `main`, the release will fail at its very last step.

**Suggested fix:** replace `git add .` with explicit pathspecs (`"$CHANGE_LOG"
"$SUBMODULE_XCFRAMEWORK"`), add `-S`, and drop the `-x` from `git clean` — or drop the clean
entirely and let the caller decide.

---

## Fixed

| # | What it was |
|---|---|
| 3 | Deployment targets disagreed. They're now iOS 15.0 and macOS 14.0 everywhere. |
| 4 | The README's build badge pointed at a missing workflow. The badge is gone. |
| 6 | The build warned that the iOS device library wasn't copied, although it was. The warning is gone and the published framework includes it. |
| 9 | The macOS 15 workflow was labelled macOS 14. |
| 13 | A leftover `TAG_MESSAGE_FILE.tmp` could affect the next release. The release script now starts it afresh. |
| 16.1 | A typo in the release script stopped every release at the stash step. |
| 16.6 | An interrupted release left its changelog in the stash. The next run now finds it and offers to undo it. |
| 17 | iOS builds failed with `Undefined symbols: _UIApplicationMain`, because a new Rust dependency needed UIKit. Both iOS targets now link it. Any new `pact_ffi` can cause this kind of failure, so build all three schemes before a release. |
