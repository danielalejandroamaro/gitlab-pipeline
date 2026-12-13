# GitLab Pipeline Watcher

JetBrains IDE plugin (IntelliJ IDEA, WebStorm, PyCharm, GoLand, Rider, …) that follows GitLab CI pipelines from inside the IDE, reusing the authentication of the official JetBrains [GitLab plugin](https://plugins.jetbrains.com/plugin/22857-gitlab). Works with self-hosted GitLab instances without any plugin-specific configuration: if you already have an account set up under `Settings → Version Control → GitLab`, this plugin reuses it.

![Build](https://github.com/danielalejandroamaro/gitlab-pipeline/workflows/Build/badge.svg)

## What it does

- **"GitLab Pipelines" tool window** (bottom of the IDE) with an icon-tagged tree of recent pipelines: status, ref, short sha, source, how long ago it ran, and a `+N` badge when several tags ran pipelines on the same commit. Selecting a pipeline shows a details strip under the tree: its `#id` and every tag on that commit, each with a copy button. Double-click copies the version (ref/tag). On a job: right-click → *View log* opens its log read-only in an editor tab (searchable, copyable), and double-clicking a failed job does the same; other jobs open in the browser.
- **Animated status bar widget** while a pipeline is `running`: an 8-frame spinner using IntelliJ's native icons; when the pipeline reaches a terminal state the icon freezes (green tick, red cross, cancel, skipped…). Tooltip with ID, status, ref and sha. Click → opens the pipeline.
- **Tag-push detection** via `git4idea.push.GitPushListener`: any successful push from inside the IDE starts a follow loop that polls GitLab until it finds the pipeline triggered by the tag, then follows it through to terminal. The tool window auto-opens at the start of a follow and you get a notification; on terminal another notification shows duration and result.
- **Auto-disabled when there is no `.gitlab-ci.yml`**: if the project doesn't have the file, the tool window and the widget stay hidden. If you create or delete the file at runtime, the plugin reacts via `AsyncFileListener` without restarting the IDE.
- **English, Spanish and Simplified Chinese UI**: follows the IDE language by default; `Settings → Tools → GitLab Pipeline Watcher → Plugin language` overrides it (the only way to get Spanish, since JetBrains ships no Spanish language pack).

## Requirements

- IntelliJ Platform-based IDE, build `252` or later (IDEA / WebStorm / PyCharm / etc., version 2025.2+).
- **Official GitLab plugin** ([Marketplace 22857](https://plugins.jetbrains.com/plugin/22857-gitlab)) installed and with at least one account configured (`Settings → Version Control → GitLab → Add account…`). On IDEA Ultimate it's bundled; on WebStorm/PyCharm/GoLand/Rider you install it manually from the Marketplace.
- Git plugin enabled (bundled and enabled by default on every JetBrains IDE).
- A GitLab Personal Access Token with `api` + `read_repository` scopes.

## Installation (manual, while not yet published on the Marketplace)

1. Download `gitlab-pipeline-watcher-X.Y.Z.zip` from [Releases](https://github.com/danielalejandroamaro/gitlab-pipeline/releases).
2. In the IDE: `Settings (Ctrl+Alt+S)` → `Plugins` → cog icon top-right → `Install plugin from disk…` → pick the zip.
3. Restart when prompted.

## Configuration

Zero plugin-specific configuration. The plugin reads:

- Accounts + tokens from the official GitLab plugin (`GitLabAccountManager.accountsState` + `findCredentials(account)`).
- The first git remote in the project whose host matches one of those accounts (fallback: `origin`).

If the plugin can't locate the project on GitLab, the tool window says so explicitly ("No GitLab account configured for X" / "Could not resolve project X on Y").

## How it works internally

| Component | File | Role |
| --- | --- | --- |
| `GitLabAuthBridge` | `auth/GitLabAuthBridge.kt` | Reads accounts and tokens from the official plugin; matches remote ↔ account by host. |
| `GitLabApiClient` | `api/GitLabApiClient.kt` | HTTP v4 client on top of `HttpRequests` with `PRIVATE-TOKEN` header. |
| `GitLabPipelineService` | `services/GitLabPipelineService.kt` | Project-level service with `StateFlow<State>`; `refresh()`, `onPushDetected()`, `followTag()`. |
| `PipelinePushListener` | `git/PipelinePushListener.kt` | Subscribed to topic `git4idea.push.GitPushListener`. |
| `PipelineToolWindowFactory` | `toolWindow/PipelineToolWindowFactory.kt` | Pipelines tree view. |
| `PipelineStatusBarWidget` | `statusBar/PipelineStatusBarWidget.kt` | Animated status bar widget. |
| `GitLabCiDetector` + `PipelineWatcherActivity` | `services/`, `startup/` | Conditional activation/deactivation based on `.gitlab-ci.yml`. |

After a push, polling snapshots the maximum tag-pipeline id we know about and looks for one with a larger `id` for roughly 10 minutes (every 2 s for the first 5 attempts, then every 10 s). Once found, it reads the pipeline every 8 s until terminal.

### DumbAware

`PipelineToolWindowFactory` implements `DumbAware`: the plugin only talks HTTP to GitLab and never touches PSI or indexes, so the tool window stays usable while the IDE is indexing. Without it the platform replaces the whole tool window with *"This view is not available until indexes are built"* for as long as the project is in dumb mode. In projects whose files keep changing (a dev server or build writing into the tree) the IDE re-enters dumb mode over and over, which looked like the tool window "disconnecting" a few seconds after showing up, with nothing in `idea.log` (PyCharm 2026.2, db-user-manager, 2026-10-26: 50 min in dumb mode).

## Known limitations

- **CLI pushes** (outside the IDE) don't fire `GitPushListener`, so the automatic follow doesn't kick in. Workaround: hit Refresh in the tool window. Possible future iteration: periodic polling with `Alarm` while the tool window is visible.
- **Identifying the pushed tag**: `GitPushRepoResult` only exposes branch-level info reliably, so instead of reading the tag off the result we snapshot the max tag-pipeline id and look for a newer one on GitLab. Works fine, but it does assume the push and the GitLab pipeline trigger happen within the polling window.

## Development

### 📦 Where the `.zip` ends up

```
build\distributions\gitlab-pipeline-watcher-<version>.zip
```

**Always** there. Typical absolute path on this machine: `C:\work\gitlab-pipeline\build\distributions\gitlab-pipeline-watcher-<version>.zip`. To open it in Explorer without thinking: `make open-dist` (or `make install`, which builds and opens the folder in one go).

### Commands

```bash
make                # build → build\distributions\gitlab-pipeline-watcher-<version>.zip
make dev            # Sandbox IDE with the plugin pre-loaded (does not install)
make install        # Build + open build\distributions\ in Explorer
make rebuild        # Clean + build (fresh zip)
make zip            # Print the absolute path of the generated .zip
make open-dist      # Open build\distributions\ in Explorer
make help           # List every target
```

If you'd rather go straight to gradle (with `JAVA_HOME` configured):

```bash
./gradlew buildPlugin   # Output: build/distributions/gitlab-pipeline-watcher-<version>.zip
./gradlew runIde        # Sandbox IDE with the plugin loaded
./gradlew test          # Tests
```

Stack: Kotlin 2.5, IntelliJ Platform Gradle Plugin 2.20, Gradle 9.9, JDK 21 (tested with Microsoft OpenJDK 21).

Build notes:

- `instrumentCode = false` in `build.gradle.kts` — there are no `.form` files or `@NotNull` to instrument, and it also sidesteps an IPP 2.16 bug that on non-JBR JDKs looks for `$JAVA_HOME\Packages` and crashes.
- `apiVersion`/`languageVersion = 2.2` in `build.gradle.kts`: the compiler is Kotlin 2.5, but IDE 2025.2 bundles a 2.2 stdlib. Left at the compiler's own version, it writes coroutine `@DebugMetadata(v=2)`, which that stdlib rejects (`Debug metadata version mismatch. Expected: 1, got 2`) whenever the coroutine debug probes walk a continuation of ours. The sandbox (`runIde`, internal mode) always has the probes on, so there it broke the GitLab token lookup (`No GitLab account configured` + "IDE error occurred"). Raise it together with the minimum platform (`sinceBuild`) (2026-09-29). Kotlin 2.5 already warns that language version 2.2 is deprecated (asks for 2.3); still `v=1` as of 2026-12-12.
- `autoReload = false`: with it on, the `runIde` sandbox detected the freshly copied `.jar` as "changed" right after startup and hot-reloaded the plugin. That dropped the tool window, and `PluginSearchableOptionContributor` crashed on the stale descriptor (`Can't find bundle for base name messages.PipelineBundle`). After a `buildPlugin`, restart the sandbox to pick up changes (2026-09-29).
- Dependencies declared with the modern `<dependencies><plugin id="..."/></dependencies>` syntax instead of legacy `<depends>` — avoids a stale Plugin Manager UI warning on 2026.1.

### Release and CHANGELOG

`CHANGELOG.md` follows Keep a Changelog, with one deviation from the IntelliJ Platform Plugin Template: versions are promoted by hand, not by a bot PR.

- **`## [Unreleased]` is permanent.** The *Release draft* job in `build.yml` runs `getChangelog --unreleased` on every push to `main`, uses the output as the body of the GitHub draft release, and fails with `MissingVersionException` if the section is missing.
- **Notes for the release in progress go inside `[Unreleased]`**, under a `<!-- vX.Y.Z (pendiente de promoción) -->` marker, so they become the draft's body. The intro paragraph of each version is written for plugin users (what they can do now, no file paths or APIs); the bullets stay technical. The draft body becomes Marketplace's *What's New*, so before publishing, the user-facing intro goes on top and the technical bullets below a `---` (2026-12-13: the 1.0.6 *What's New* opened with file paths and API names).
- **Once the GitHub release is published, the marker becomes `## [X.Y.Z] - <publish date>`** and a `[X.Y.Z]: …compare/vPREV...vX.Y.Z` link is added at the bottom (with `[Unreleased]` re-pointed to `vX.Y.Z...HEAD`). This goes into the next commit. As a result `[Unreleased]` only ever holds the next version, and the next draft's body doesn't carry old notes.
- **Why `release.yml` no longer patches the changelog** (2026-12-12): the template's *Patch Changelog* step ran `patchChangelog --release-note-file=<release body>`, and *Create Pull Request* opened a `Changelog update - vX.Y.Z` PR. `patchChangelog` turns the **whole** `[Unreleased]` section into one version. Here `[Unreleased]` had been holding several unpromoted versions at once (1.0.2, 1.0.3 and 1.0.4). So each bot PR (#33, #38, #41) merged them all under a single heading, dropped the earlier versions' entries and intro paragraphs, and, because the PRs were never merged, conflicted with each other. They were closed unmerged and 1.0.2–1.0.4 were promoted by hand. Both steps, and the `pull-requests: write` permission they needed, were removed.

### Plugin Verifier

`verifyPlugin` runs with `failureLevel = FailureLevel.ALL`: **any** verifier finding fails the build — including deprecated, experimental, internal and scheduled-for-removal API usages. The plugin is verifier-clean since 1.0.0, so a new warning is a regression, not noise.

- **`jvmDefault = JvmDefaultMode.NO_COMPATIBILITY`** (`kotlin { compilerOptions }` in `build.gradle.kts`) is what makes that possible. In the default mode `kotlinc` emits a bridge override in our classes for every method with a default body in the platform interfaces we implement, and each bridge `invokespecial`s the interface method. The verifier counts those as usages (overridden + invoked, hence the "(2)" per method), so the plugin was reported for APIs it never calls: `ToolWindowFactory.isApplicable/isDoNotActivateOnStart` (deprecated), `ToolWindowFactory.getAnchor/getIcon/manage` and `GitPushListener.onCompleted(…, Map)` (experimental), `StatusBarWidget.MultipleTextValuesPresentation.getMaxValue/getPopupStep` (deprecated). With `NO_COMPATIBILITY` no bridges are generated and the IDE resolves the interface defaults directly.
- **History**: from 0.0.17 to 0.1.4 `failureLevel` excluded `DEPRECATED_API_USAGES`, `EXPERIMENTAL_API_USAGES` and `INTERNAL_API_USAGES`, because those bridges made every tag build red regardless of real regressions. Removed in 1.0.0.
- **Checking locally without downloading every IDE**: `javap -c -p` on `build/classes/kotlin/main/**` to look for the method names, or run the verifier CLI (`verifier-cli-<ver>-all.jar check-plugin <zip> <ide-dir>`) against the IDE already cached by Gradle under `~/.gradle/caches/*/transforms/*/transformed/ideaIU-*`.

## License

Released under the **GNU AGPL v3** (full text in [`LICENSE`](LICENSE)).

Practical summary of what AGPL v3 lets you do:

- **Personal or internal team use**: free. Install, modify, share with your team without asking.
- **Public fork**: free, as long as your fork is also published under AGPL v3 and keeps the copyright notice.
- **Distributing a derivative work** (modified or not): you must publish the source code of the derivative under AGPL v3.
- **Serving as SaaS / remote IDE / Code With Me**: this also counts as "distribution" under AGPL — if you expose this plugin's functionality to external users, you must publish the source.

### Commercial license (dual licensing)

If you want to use this plugin **embedded in a closed-source product**, **resell it**, **bundle it into a commercial offering without opening your own code**, or otherwise do something AGPL v3 forbids — contact **danielalejandro.amaroramos@gmail.com** to negotiate a separate commercial license.

This plugin is **not affiliated with, endorsed by, sponsored by, or approved by GitLab Inc.** GitLab is a registered trademark of GitLab Inc.

## Credits

Built on top of JetBrains' [IntelliJ Platform Plugin Template](https://github.com/JetBrains/intellij-platform-plugin-template).
