# Known issues

What is broken or stale in this repository, checked on 25 December 2026. Numbers
stay the same when an item is fixed, because other documents refer to them.
Fixed items are listed first, followed by what's still open.

---

## Fixed

| # | What it was |
|---|---|
| 2 | Pull requests weren't tested, yet merging any of them created or updated a GitHub release. They're now tested, and only the release script's own pull requests create a release. |
| 3 | Deployment targets disagreed. They're now iOS 15.0 and macOS 14.0 everywhere. |
| 4 | The README's build badge pointed at a missing workflow. The badge is gone. |
| 5 | The setup script didn't install `cmake`, which the Rust build needs. It does now, and no longer installs `doxygen`, which nothing used. |
| 6 | The build warned that the iOS device library wasn't copied, although it was. The warning is gone and the published framework includes it. |
| 7 | `libpact_ffi.md` in `Resources` described an old build and told people to commit Intel binaries. It's been removed. |
| 8 | `lint_project` used the wrong case for a file name, which fails on a case-sensitive disk, and couldn't be run by hand. |
| 9 | The macOS 15 workflow was labelled macOS 14. |
| 10 | `build_xcframework` set the same variable twice. |
| 11 | `config.sh` had a setting that nothing used. |
| 12 | An empty `swiftlint.txt` was in the repository. |
| 13 | A leftover `TAG_MESSAGE_FILE.tmp` could affect the next release. The release script now starts it afresh. |
| 15 | The Xcode version check looks inverted but works. It now has a comment that explains it. |
| 16.1 | A typo in the release script stopped every release at the stash step. |
| 16.2–16.5 | At the end of a release, the script committed everything in the folder to the local `main`, left a stash behind and deleted the Rust libraries. It now does none of these, and doesn't use the stash for the changelog. |
| 16.6 | An interrupted release left its changelog hidden in the stash. The next run now offers to undo an interrupted release, and the changelog no longer goes through the stash. |
| 17 | iOS builds failed with `Undefined symbols: _UIApplicationMain`, because a new Rust dependency needed UIKit. Both iOS targets now link it. Any new `pact_ffi` can cause this kind of failure, so build all three schemes before a release. |

---

## Still open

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
and the `#if SWIFT_PACKAGE` branches. Until then it blocks nobody, but
anyone who opens the folder in Xcode or runs `swift build` hits it first.

### 14. Release tags may contain spaces

`release -d "some description"` produces a tag like `v1.2.3 - some description`
([`version_numbers.sh`](../Support/Scripts/CI/version_numbers.sh)). Git permits it, and
the `release` script compensates by substituting `_` when deriving the branch name, but the tag itself,
the release title, and the `.zip` filename all carry the spaces. Recommend dropping `-d`, or
slugifying the description.
