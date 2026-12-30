# AGENTS.md: Blend (fork of OpenMinis)

One file for every AI agent (Claude, Gemini, Codex, others). Project map, rules and change log all live here.
Do not create per-agent folders or copies (no `.claude/`, no `CLAUDE.md`/`GEMINI.md` duplicates).

## 1. Rules (mandatory)
1. Read this file and `git log -10` before changing anything.
2. Every change gets one line in **Change log** (section 9) in the same commit. If a change moves or adds a feature, update sections 4-6 too.
3. Work on the existing `main` branch. Do not create or switch branches.
4. Before writing new code for a job, find and remove older code that does the same or a related job.
5. Do the work yourself (no sub-agents). Keep token use low.
6. This repo is **public**. Never commit keys, tokens, keystores, private server addresses or internal details of other products.
7. Never claim a feature works without saying how it was checked (code read / unit test / build / device).
8. UI text goes in `res/values*/strings*.xml`, never hard-coded.

## 2. What this is
- Upstream: `OpenMinis/OpenMinis`, an on-device AI agent app for iOS and Android: the user's own LLM keys, an Alpine Linux shell, browser automation, skills, memory, phone integration.
- This fork: being re-engineered into **Blend**, the CodeBlender assistant app, **Android first**, fast on 2-4 GB RAM phones.
- Base commit: `91901db` (upstream v1.16, Android `1.16-beta.10`, versionCode 48). Upstream is a mirror and takes no PRs.

## 3. License duties (GPL-3.0; links PRoot GPLv2 and iSH GPLv3)
- Renaming, changing and selling/publishing are allowed.
- Must: keep `LICENSE`, `THIRD_PARTY_LICENSES.md` and copyright notices; publish the full source of every distributed build under GPL-3.0; say prominently that it is a modified version of OpenMinis, with the date; show licences inside the app.
- The licence does not give upstream's brand: replace the OpenMinis/Minis name, icon, links, e-mail and Telegram.

## 4. Architecture (Android, `src/android/app/src/main`)
Kotlin + Jetpack Compose; Room + DataStore + EncryptedSharedPreferences; OkHttp/SSE; JNI in `cpp/` (PTY, crash handler, jieba); arm64-v8a only; minSdk 26, targetSdk 35, compileSdk 36, JDK 17, AGP 8.7.3, Kotlin 2.1.0.

Flow: `ui/chat/ChatScreen` -> `ChatViewModel` (agent loop, system prompt) -> `provider/*` (model API) -> tool calls (`tools/`) -> `shell_execute` runs in PRoot+Alpine (`sandbox/`) -> `android-*` / `minis-*` shell commands go back to Kotlin over the native-offload socket (`sandbox/NativeOffload.kt`, handlers in `sandbox/offload/`, registered in `MinisApp.kt`).

Sandbox: Alpine 3.21.3 aarch64 minirootfs bundled as an asset, extracted to `files/alpine-rootfs` by `sandbox/RootfsManager`. PRoot runs as `libproot.so` from `nativeLibraryDir` (Android forbids executing from app data). Guest data is under `/var/minis` (workspace, shared, skills, memory, attachments, mounts, offloads, docs).

Model tools: `shell_execute`, `file_read`, `file_write`, `file_edit`, `read_image`, `browser_use`, `memory_get`, `memory_write`, `user_ask`, `subagent_task`.

### File map (`java/com/openminis/app`)
| Folder | Job |
|---|---|
| `MinisApp.kt`, `MainActivity.kt` | start-up, offload registration |
| `ui/chat` (`ChatScreen`, `ChatViewModel`: very large) | chat, agent loop, voice panel, share, search |
| `ui/sessions` | chat list, folders, pin, search |
| `ui/settings` | all settings screens |
| `ui/navigation` | routes |
| `ui/terminal` | interactive terminal + ANSI emulator |
| `ui/sandbox` | rootfs, file browser, DNS, package mirrors |
| `ui/browser`, `browser` | in-app browser and automation |
| `ui/scheduled`, `scheduled` | timed AI tasks |
| `provider`, `auth` | model providers, OAuth/device sign-in |
| `tools`, `agent` | tool definitions, sub-agents, loop limits, Soul |
| `sandbox`, `terminal` | PRoot, shells, offload server |
| `offload` | alarm, calendar, media, weather, Shizuku managers |
| `accessibility` | screen automation service |
| `data` | Room DB, repositories, context compaction, update checker |
| `backup` | encrypted backup/restore, rclone destinations |
| `network` | proxy, DNS, embedded Tailscale |
| `speech` | speech-to-text, TTS, voice activity detection |
| `mcp`, `data/repository/MCPRepository` | MCP server sign-in and settings |
| `config` | `minis-config` with audit and revert |
| `fileguard` | delete protection and Trash |
| `service`, `notification` | foreground services, overlay, notifications |
| `share`, `deeplink`, `widget`, `webapp` | share sheet, `minis://` links, home widgets, web apps |
| `quota`, `usage`, `stats` | provider quota, token usage, optional statistics |
| `debug` | local debug server (debug builds only) |
| `crash`, `diagnostics`, `logging` | local crash files and logs |

Other folders: `src/android/manual` (in-app manual, packed into the APK; best per-feature reference), `src/shared` (rules and test vectors shared with iOS), `src/ios` (Swift app, not part of Blend yet), `deps/` (PRoot, talloc, rclone, iSH, FFmpeg, LAME build scripts), `scripts/`, `docs/specs`.

## 5. Features (Android)
Status on 2026-12-30: **code** = implementation present and read at file/entry level; nothing has been built or run on a device yet. Update this column after builds and device tests.

| Feature | Notes | Status |
|---|---|---|
| Chat with streaming, markdown, KaTeX, thinking levels, queued messages, retry, edit/resend | | code |
| `/compact`, `/memory`, `/thinking`, `/clear`, `/<skill>`, MCP slash entries, @file mentions | | code |
| Providers: Anthropic, Gemini, OpenAI, Responses API, OpenRouter, xAI, Kimi Code, GitHub Copilot, custom base URL | keys or account sign-in | code |
| Antigravity provider | `isUsable = false` | disabled |
| Model groups (fallback/load balance), model catalogue, quota, token usage | | code |
| Sub-agents (delegate, steer, resume) | costs extra model runs | code |
| Skills (`SKILL.md` folders, install from GitHub) | | code |
| Memory, Soul (persona file), environment variables | | code |
| MCP client (`minis-mcp-cli`, Python in Alpine) | needs python3 + httpx installed at run time | code |
| Alpine shell, `apk add`, interactive terminal | | code |
| File browser, mounted phone folders, shared folders, delete guard + Trash | | code |
| In-app browser + `browser_use` (tabs, click, type, JS, cookies, screenshots) | | code |
| Phone commands: alarm, calendar, clipboard, contacts, device, location, notification, open, photos, player, speak, speech, weather | `android-*` | code |
| Screen control: `android-a11y-cli` | `dialog watch` and `extract table` return NOT_IMPLEMENTED | code, 2 gaps |
| `android-shizuku-cli` (privileged control) | needs Shizuku/AXManager | code |
| `minis-config`, `-model-use`, `-scheduled`, `-sessions-cli`, `-browser-use`, `-open`, `trash` | | code |
| Scheduled AI tasks | | code |
| Voice input (cloud or system ASR, Silero VAD), read aloud | | code |
| Backup/restore (encrypted; S3, WebDAV, SMB, SFTP, FTP via rclone) | | code |
| Network: proxy, DNS, routing, Tailscale | | code |
| Widgets (chats, quick actions, usage), launcher shortcuts, share target, floating chat, Android 16 live updates | | code |
| Web apps "Pin to Home Screen" | UI hidden upstream (`TODO(webapp-hidden)`) | hidden |
| Health data | `offload/HealthManager.kt` is a stub and no command uses it | **not working** |
| Claude OAuth sign-in | fails unless a prompt value is injected at build (`provider-customization.properties`) | off by default |
| Self update | checks and installs from OpenMinis GitHub releases | **must remove** |
| Usage statistics | does nothing without a build-time endpoint | off by default |
| Health/HomeKit/Reminders/Bluetooth/NFC in README | iOS only | n/a on Android |

iOS (`src/ios`) additionally has HealthKit, HomeKit, Bluetooth, Bonjour, NFC, Reminders, Maps, Vision, NLP, FFmpeg offloads, share/widget/file-provider extensions and iCloud sync.

## 6. Build (Android)
```sh
git submodule update --init deps/proot
./deps/build_proot.sh && ./scripts/prepare_android_sandbox.sh
./deps/build_rclone_android.sh
mkdir -p src/android/app/libs && cp deps/build/rclone/rclone.aar src/android/app/libs/
cp src/android/app/provider-customization.properties.example src/android/app/provider-customization.properties
cd src/android && ./gradlew :app:assembleDebug        # app/build/outputs/apk/debug/
./gradlew :app:testDebugUnitTest
```
Needs JDK 17, SDK 36, NDK r28+, CMake 3.22.1, Go 1.25+, gomobile. These scripts are bash: on Windows use WSL.
Store bundle: `./gradlew :app:bundleStoreRelease`. Details: `BUILDING.md`.

## 7. Blend plan
1. Brand: name Blend, new applicationId (permanent once published), icon, About/links, remove self update and upstream links. Keep internal package `com.openminis.app`, `/var/minis` and `minis-*` names unless there is a reason to break them.
2. Low-end phones (2-4 GB RAM): measure first; keep Alpine; lazy-start the sandbox, browser and voice models; drop unused heavy parts (Tailscale/rclone, ONNX VAD) if not wanted; turn on R8 + resource shrinking.
3. CodeBlender features: not defined yet. Do not invent them.
4. Test build, then device test, then Play Store.

## 8. Play Store checklist (checked 2026-12-30; re-check before submitting)
- [ ] targetSdk 36 (required for new apps since 2026-08-31).
- [ ] No self update / `REQUEST_INSTALL_PACKAGES` (Play bans updating outside Play).
- [ ] **Biggest risk:** Play bans downloading executable code (dex/JAR/.so) from outside Play; code in a VM or interpreter is exempt. `apk add` downloads native binaries into PRoot, which may not count as exempt. Decide: keep and accept review risk, or ship a fixed package set in the store build.
- [ ] Foreground service type: agent service uses `mediaPlayback` without playing media; change it for Play.
- [ ] Review or remove: `MANAGE_EXTERNAL_STORAGE`, Accessibility service, `WRITE_SECURE_SETTINGS`, Shizuku, overlay, exact alarm, battery-optimisation request, broad photo access, contacts.
- [ ] Remove sign-ins that pose as other companies' own apps (`auth/ClaudeCliMimicryHeaders`, Claude/Antigravity/Gemini/Codex/Copilot account sign-in): provider-terms risk. Keep API keys.
- [ ] Privacy policy URL, Data safety form, in-app way to report AI output.
- [ ] 16 KB page size: verify every `.so` in the built APK (`libproot-loader32.so` is 4 KB aligned).
- [ ] Own release keystore, kept outside the repo.

## 9. Change log
| Date | Agent | Change |
|---|---|---|
| 2026-12-30 | Claude | Added this file after scanning the repo at `91901db`. |
| 2026-12-30 | Claude | Added `.github/workflows/android-test-build.yml`: debug APK and unit tests on GitHub Actions. |
