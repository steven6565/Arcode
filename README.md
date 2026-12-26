# Arcode for Android

[![Android CI & Pre-Release](https://img.shields.io/badge/build-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](.github/workflows/build-android.yml)
[![Platform](https://img.shields.io/badge/Android-API%2024%2B%20(ARM64%20%7C%20x86__64)-3DDC84?logo=android&logoColor=white)](app/build.gradle.kts)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose%20M3-7F52FF?logo=kotlin&logoColor=white)](app/src/main/java/com/example)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An open-source, activation-free Android port of the **Arcode** desktop AI coding IDE (`https://github.com/e2sy/arcode-opensource.git`), built natively with **Kotlin**, **Jetpack Compose (Material 3)**, **LiteRT-LM**, **JGit**, **Room**, and **OkHttp SSE**.

- **Package ID:** `com.arcode.mobile`
- **Minimum SDK:** Android 7.0 (API 24) · **Target / Compile SDK:** API 37
- **Architectures:** `arm64-v8a` & `x86_64` (includes native `liblitertlm_jni.so`)

---

## Features

### Authentic Arcode Design
- **All 36 original themes** (`oc-2` default plus 35 built-in light and dark palettes extracted verbatim from the original desktop renderer).
- **Bundled typography:** **Inter** + **JetBrains Mono** shipped locally in `res/font/`.
- **Adaptive layouts:** Compact portrait navigation drawer + bottom bar, expanding to a persistent sidebar on landscape and tablets. Edge-to-edge system insets, keyboard-aware layout, and hardware back-navigation support.
- **Original branding:** Authentic `ae` adaptive launcher mark.

### Multi-Engine AI Coding
- **OpenCode Native (52 models):** Full catalog including `deepseek-v4.1-flash-free`, `deepseek-v4-flash-free`, `big-pickle`, `grok-code`, `glm-5-free`, `kimi-k2.5-free`, `minimax-m3-free`, `qwen3.6-plus-free`, `qwen4-max-free`, and more.
- **Direct HTTPS SSE Streaming:** DeepSeek, OpenAI, Google Gemini, Anthropic, OpenRouter (including `:free` models), Ollama (local/LAN), Localhost/Termux (OpenAI-compatible), and custom endpoints.
- **Searchable model picker** across all configured providers.
- **OpenCode Server Mode:** Basic-Auth connection to a local Termux `opencode serve` instance (`http://127.0.0.1:4096`) or private remote server.
- **Agent modes:** Build, Plan (read-only), Review, Debug, and Docs with distinct system prompts.
- **Tool calling with approval gates:** `list_files`, `read_file`, `write_file`, `edit_file`, and `search_files` scoped strictly to the active workspace root, with Allow Once / Always Allow / Deny dialogs, path-traversal protection, and restore snapshots.

### Offline Local AI Mode (LiteRT-LM)
Run AI coding models completely on-device with **zero login, registration, or API keys** via `litertlm-android:0.18.0` (single-thread executor, GPU-to-CPU fallback, session continuation).

Models are **not bundled** inside the APK — download them on demand into app-private storage (`filesDir/litert_models/`) with resumable HTTPS transfers, free-space checks, and size verification, or import your own `.litertlm` / `.task` file via the Android Storage Access Framework.

| Model | ID | Approx. Size | Rec. RAM | Badge |
| --- | --- | --- | --- | --- |
| **Gemma 3 1B IT (Compact)** | `gemma3-1b-it` | ~584 MB | 4 GB | `COMPACT` |
| **Qwen3 0.6B (Fast Offline)** | `qwen3-0.6b` | ~614 MB | 4 GB | `FAST` |
| **Qwen3 1.7B (Balanced)** | `qwen3-1.7b` | ~1.63 GB | 6 GB | `BALANCED` |
| **Gemma 4 E2B IT (Coding)** | `gemma-4-e2b-it` | ~2.58 GB | 6 GB | `RECOMMENDED` |
| **Qwen2.5-Coder 3B (Code)** | `qwen2.5-coder-3b` | ~3.40 GB | 8 GB | `CODING` |

*All built-in downloads come directly from Hugging Face `litert-community` repositories. Custom `.litertlm` and `.task` files can also be imported locally.*

### Smart Quota Handling, Auto Local Fallback & Local Usage Shield
- **Clear cloud vs. local separation:** `AiErrorClassifier` distinguishes upstream provider errors (such as `"Free usage limit reached"` or HTTP 429) from Arcode's own local usage ledger.
- **Auto Local Fallback pill:** Positioned beside **Auto reset** in the bottom Usage Toolbar. When enabled, automatically performs a single-hop switch to an installed local model if a cloud provider is rate-limited, out of quota, or unreachable — with provider cooldowns and duplicate-message guards to stop retry loops.
- **Local Usage Shield & Auto Reset:** Tracks local request/token estimates (`ceil(chars / 4)`), shows daily reset countdown, and supports manual **Reset local limit** plus automatic daily rollover.
- **Local Endpoint Discovery:** Real HTTP health checks and automatic model detection for Ollama (`127.0.0.1:11434`), Termux OpenCode (`127.0.0.1:4096`), and custom OpenAI-compatible localhost URLs.

### Workspace, Editor, Terminal, Git & Previews
- **Project Workspace & File Manager:** Create/open local projects, Android SAF folder import, ZIP import/export (Zip Slip protected), file tree CRUD (copy/cut/paste/rename/delete), and project-wide text search.
- **Multi-Tab Code Editor:** Syntax highlighting driven by the active theme tokens, line numbers, find & replace, undo/redo, auto-save, and unsaved-changes confirmation.
- **Real ANSI Terminal:** Non-root local Android `sh` via `ProcessBuilder` with multiple tabs, command history, ANSI SGR color rendering, process interrupt, font-size control, and accessory key bar (`ESC | TAB | CTRL | ALT | SHIFT | ↑ | ↓ | ← | →`).
- **Git & Diff Viewer (JGit `5.13.3`):** Init, clone, status, branch switching, stage/unstage, commit, pull, push, commit history, restore with confirmation, and unified/side-by-side diffs.
- **Document & Office Previews:** Native PDF (`PdfRenderer`), images, Markdown, sandboxed HTML (no JS bridge), formatted JSON, and read-only native OOXML previews for DOCX, XLSX, and PPTX.

### Security & Privacy
- **Hardware-backed encryption:** API keys, OpenCode server password, and GitHub PAT are encrypted using **Android Keystore (`AES/GCM/NoPadding`)**.
- **No secret backups:** Sensitive credentials are excluded from Android Auto Backup.
- **Network safety:** Cleartext HTTP is restricted to loopback (`127.0.0.1` / `localhost`). Supports optional user-configured standard HTTP proxy routing.
- **Secret redaction:** Masks common key/token patterns (`ghp_*`, `sk-*`) in logs/output.

---

## Optional Local Server Setup (Termux / Ollama)

Android cannot run Windows desktop executables (`opencode-cli.exe`) directly inside an unrooted app sandbox. For CLI-backed OpenCode execution or larger LAN/localhost models:

### OpenCode Server (via Termux)
```bash
pkg install nodejs
npm install -g opencode-ai
opencode serve --hostname 127.0.0.1 --port 4096
```
Then open **Settings → OpenCode Engine**, select **OpenCode Server**, set the URL to `http://127.0.0.1:4096`, and tap **Save & Test OpenCode Server**.

### Ollama (Local or LAN)
Install Ollama on your machine or local host, pull a model (for example `ollama pull qwen2.5-coder:7b`), and probe or configure `http://127.0.0.1:11434/v1` under **Settings → Local AI**.

---

## Architecture Overview

```text
app/src/main/java/com/example/
├── MainActivity.kt        # Single-activity entry point with edge-to-edge setup
├── data/                  # Room database, DAOs, DataStore preferences, Keystore secret store, repository
├── engine/                # SSE clients, LiteRT-LM runtime & model catalog, endpoint scanner, error classifier, tools
├── terminal/              # Multi-tab local Android shell (ProcessBuilder) & ANSI parser
├── workspace/             # File tree, SAF/ZIP manager, JGit service, diff engine, document/OOXML previews
└── ui/                    # Jetpack Compose M3 screens, dialogs, editor, terminal, Git UI, and all 36 themes
```

---

## Building Locally

### Prerequisites
- JDK 17+
- Android SDK (API 37 platform & build-tools)

### Commands
```bash
# Run JVM & Robolectric unit tests
./gradlew :app:testDebugUnitTest --no-daemon

# Build debug APK (arm64-v8a + x86_64)
./gradlew :app:assembleDebug --no-daemon
```
The compiled debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

---

## GitHub Actions Builds & Automated Pre-Releases

This repository ships with [`.github/workflows/build-android.yml`](.github/workflows/build-android.yml), which automatically:
1. Runs unit tests (`:app:testDebugUnitTest`).
2. Builds `Arcode-Android-debug.apk` (decodes `debug.keystore.base64` or generates a CI debug keystore automatically).
3. Verifies the APK signature with `apksigner` and inspects packaged `arm64-v8a` / `x86_64` LiteRT-LM native libraries.
4. Optionally builds and signs `Arcode-Android-release.apk` when signing secrets are configured.
5. Generates `SHA256SUMS.txt` and uploads build artifacts.
6. **Publishes a GitHub Pre-release** with attached APK(s) and checksums automatically on any `v*` tag push or manual workflow run.

### Publishing a Pre-Release
1. Push this project to a new GitHub repository (from AI Studio's **GitHub** button or via `git push`).
2. **Option A — Push a tag:**
   ```bash
   git tag v1.0.0-pre.1
   git push origin v1.0.0-pre.1
   ```
3. **Option B — Manual run:**
   Open **Actions → Build Arcode Android APK → Run workflow**, keep **Publish built APK(s) as a GitHub Pre-release** checked, enter your tag name (default `v1.0.0-pre.1`), and click **Run workflow**.

### Optional Signed Release Secrets
To also build and attach `Arcode-Android-release.apk`, add these repository secrets under **Settings → Secrets and variables → Actions**:
- `ANDROID_KEYSTORE_BASE64` — Base64-encoded upload keystore (`.jks`)
- `STORE_PASSWORD` — Keystore password
- `KEY_PASSWORD` — Upload key password

---

## Feature Parity & Known Limitations
See [`FEATURE_PARITY.md`](FEATURE_PARITY.md) for the full desktop-to-Android parity matrix. Notable differences:
- Windows binaries (`opencode-cli.exe`, `freebuff.exe`, `wireproxy.exe`) cannot run natively on Android.
- Automated IP/WARP/Tor rotation to bypass upstream provider quotas is intentionally excluded; standard user-configured HTTP proxy routing is supported.
- DOCX, XLSX, and PPTX previews are read-only via native OOXML parsers (desktop WASM editors are not bundled).

---

## License & Third-Party Notices
Distributed under the [MIT License](LICENSE). See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for upstream and third-party component attributions. Also viewable inside the app under **Settings → About**.
