# Knife Terminal: Tyler's combined fork

This fork (github.com/tyleryancey/knife-terminal, branch `tyler`, the default) is CW&T's Knife Terminal merged with two other forks, so one build has all of their work:

- **CW&T**: cheewee2000/knife-terminal `main`, the original. Merged through 1.4.44.
- **Eddie Cohen**: eddieinfinitemachine/knife-terminal. His sidebar work (folders, folders from disk, tabs grouped by repo under active / dormant, recent chats under a project, flag for review, claude on / off, prompt rail, saved prompts, editing typed text, the session board) and, from his `knife-2` branch, the opt-in second instance (`make install-mac-2`) and the fixes for many open tabs. His releases come from `claude/kind-archimedes-lx7tg5`; his `main` is an old 1.2.30 base, so never merge it.
- **Andrew Zuckerman**: andrewzstudio/knife-terminal `andrew`. The reworked session board (grouped by sidebar folder, Claude's menus answered on the card, keyboard control) and `scripts/install-release.sh`.

`main` here mirrors CW&T's `main`. Keep it that way, so merges from CW&T stay clean.

## Taking in later work

    git remote add cwt https://github.com/cheewee2000/knife-terminal
    git remote add eddie https://github.com/eddieinfinitemachine/knife-terminal
    git remote add andrew https://github.com/andrewzstudio/knife-terminal
    git fetch --all
    git checkout tyler && git merge cwt/main     # or eddie/knife-2, andrew/andrew

Where the three lines collide (settled once in the merge commit; expect them again):

- `apple/macOS/ContentView.swift`, the sidebar. Eddie's grouped tab list and `ProjectRow` replace CW&T's flat lists. CW&T's per-row menu items go into `tabRow(…)` (via `TabAgentMenu`) and `ProjectRow`'s context menu. `SidebarView.agentMenu` is `fileprivate static` so both can use it.
- `apple/iOS/SessionDetailView.swift` and `SessionListView.swift`. CW&T's composer and iPhone Duo split view are the structure; Eddie's theme colors, grouped rows, snippets and the mirror's text-size / actual-size menu sit on top.
- `apple/macOS/AppModel.swift`, session save and restore. The fork's `restoreCommand(for:claudeRunning:)` and saved-tab fields win; CW&T's `seen()` and collaboration mirrors stay.
- `apple/project.yml`. Keep `KNIFE_FEED_URL` on this fork's `appcast-tyler.xml`, and SwiftTerm below 1.99.

## Building and installing

Needs Xcode 27 (the iOS app uses the iOS 27.1 SDK) and xcodegen (`brew install xcodegen`). There is no CW&T signing team here, so build ad-hoc signed:

    cd apple && xcodegen generate
    xcodebuild build -project KnifeTerminal.xcodeproj -scheme KnifeMac -configuration Release \
      -derivedDataPath ../_claude_build/DerivedData -skipPackagePluginValidation \
      CODE_SIGN_STYLE=Manual CODE_SIGN_IDENTITY=- DEVELOPMENT_TEAM= CODE_SIGN_ENTITLEMENTS= \
      ENABLE_HARDENED_RUNTIME=NO ONLY_ACTIVE_ARCH=NO

If xcodegen prints `No "macOS" settings found`, it can't find its setting presets (a symlinked manual install does this). The app then builds without its Frameworks rpath and dies at launch: install it with Homebrew, or call it through a wrapper script rather than a symlink.

Bump `MARKETING_VERSION` in `apple/project.yml` for each build that gets installed.

Install with `scripts/install-release.sh "_claude_build/DerivedData/Build/Products/Release/Knife Terminal.app"`. It backs up the current app to `~/.knife/backup/`, quits Knife, swaps the app, reopens it, and puts the backup back if the new app doesn't stay open. Quitting Knife ends any Claude session running inside it, so say so before running the script. Never launch a built binary directly to test it: it shares Knife's settings and sessions. To roll back by hand, quit Knife, unzip a backup from `~/.knife/backup/` into `/Applications`, and run `xattr -dr com.apple.quarantine "/Applications/Knife Terminal.app"`.

## Releases on GitHub

`.github/workflows/fork-release.yml` builds, tests and smoke-tests every push to `tyler` that touches `apple/`, and any manual run, once Actions are enabled on the fork. It runs on the `xcode-27` image: the iOS app needs the iOS 27.1 SDK, which the `macos-26` image lacks. GitHub's macOS arm64 runners are sometimes short of capacity; a job that no runner picks up within about 15 minutes is cancelled before any step runs, and `gh run rerun <id>` tries again. It publishes `v<version>-tyler` only from a manual run with "publish" ticked or a commit whose message contains `[release]`; `scripts/install-release.sh v<version>-tyler` installs that release.

The combined merge (1.4.44 + Eddie + Andrew) was checked for syntax and for names either side removed, but not compiled when it was made: the first Actions run, or a local build, is its first real compile.

## Constraints

- Ad-hoc builds have no iCloud entitlement, so the iPhone mirror, phone pushes, session invites and phone or Siri job requests are off.
- The update feed is this fork's empty `appcast-tyler.xml`, so no CW&T, Eddie or Andrew release can replace this build. Pointing it at CW&T's `appcast.xml` would trade this fork's features for CW&T's updates.
- The bundle ID stays `com.cwandt.knifeterminal`, so settings, tabs and the sidebar carry over between this build and CW&T's.
- `tasks/todo.md` and `tasks/lessons.md` are Eddie's working notes from his fork, kept as history.
