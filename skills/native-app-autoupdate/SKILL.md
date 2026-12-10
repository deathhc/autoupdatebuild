---
name: native-app-autoupdate
description: >-
  Blueprint for building Android and Windows native applications with mandatory
  GitHub Releases auto-update (plus update.json fallback), GitHub repository setup,
  and automated GitHub Actions release workflows. Automatically triggered whenever
  creating, scaffolding, or releasing an Android or Windows native app.
---

# Native App Auto-Update & GitHub Release Blueprint

Use this workflow whenever scaffolding a new Android or Windows native application, or adding auto-update and GitHub release automation to an existing one.

## 1. Architecture Contract (All Platforms)

Every Android and Windows native application must satisfy this contract:

1. **Dual-Source Update Check (Rate-Limit Proof)**
   - **Primary:** `GET https://api.github.com/repos/<owner>/<repo>/releases/latest` (`Accept: application/vnd.github+json`, custom `User-Agent`). Parse `tag_name` (strip leading `v`/`V`), `body` (changelog), `html_url`, and find the matching platform asset (`.apk` for Android; `.exe` / `.msi` for Windows).
   - **Fallback:** `GET https://raw.githubusercontent.com/<owner>/<repo>/main/update.json`. Automatically used if the GitHub API fails or hits the unauthenticated rate limit (60 req/hr on shared IPs).
   - **Version Comparison:** Strict SemVer numeric comparison (`major.minor.patch`) against the compiled app version (`BuildConfig.VERSION_NAME` on Android; `AssemblyInformationalVersion` / `AssemblyVersion` on Windows). Return `null` when already up to date.

2. **Consistent User Experience**
   - **Silent Startup Check:** Run once asynchronously on launch; show the update dialog only if a newer version exists (never pop up error dialogs on silent startup checks when offline).
   - **Manual Check Button:** Always expose a **"Cek Pembaruan"** (Check for Updates) button in the top bar, About dialog, or Settings screen that gives clear feedback (*"Sudah versi terbaru"*, *"Pembaruan tersedia"*, or error reason).
   - **Update Dialog States:**
     - Current version `vX.Y.Z → vA.B.C` badge + scrollable changelog.
     - Download progress indicator (`%` + `MB downloaded / total MB`).
     - Safe install trigger (handles OS permissions / restart cleanly).
     - **"Browser"** fallback button opening `releasePageUrl` in case direct install is blocked.

3. **GitHub Repository & Automated Release Pipeline**
   - Default GitHub owner: `deathhc` (Public repository unless the user requests otherwise).
   - Always include:
     - Clean `.gitignore` (never commit `*.jks`, `*.keystore`, `local.properties`, secrets, or build artifacts).
     - Root `update.json` kept in sync with the latest version.
     - `.github/workflows/release.yml` triggered on pushing version tags (`v*`) to automatically build release artifacts and publish a GitHub Release.
   - Initialize Git (`git init -b main`), configure `origin` (`https://github.com/deathhc/<repo-slug>.git`), and push (or give the exact push commands if the remote repo has not been created yet).

---

## 2. Step-by-Step Execution

1. **Confirm Project Identity**
   - Pick a clean kebab-case GitHub repo name (e.g., `my-cool-app`) under `deathhc` (or user-specified owner).
   - Set initial version `1.0.0` (`versionCode = 1` on Android).

2. **Implement Platform Auto-Updater**
   - **Android (Default: Kotlin + Jetpack Compose + Material 3):** Read [references/android-kotlin-updater.md](./references/android-kotlin-updater.md).
     - If the user chose Flutter or React Native, apply the same dual-source contract and OS install flow using that stack's packages.
   - **Windows Native (Default: C# / .NET WPF or WinUI 3):** Read [references/windows-dotnet-updater.md](./references/windows-dotnet-updater.md).
     - If the user chose Tauri/Rust, C++, or Python, follow the adaptation notes in that reference.

3. **Set Up `update.json` & GitHub Actions Release Workflow**
   - Read [references/github-actions-release.md](./references/github-actions-release.md).
   - Create `update.json` at the repo root and `.github/workflows/release.yml` tailored to the app's stack.

4. **Initialize Git & Upload to GitHub**
   - Verify `.gitignore` excludes all keystores, secrets, and build folders.
   - Run `git init -b main`, stage files, and commit.
   - Add remote `origin` (`https://github.com/<owner>/<repo>.git`).
   - If the GitHub remote exists (or `gh` CLI is available and authenticated), push `main` and create/push tag `v1.0.0`. Otherwise, inform the user to create the empty public repo at `https://github.com/new` (name `<repo>`) and push `main` + `v1.0.0` to trigger the first release build.

5. **Verify Before Finishing**
   - Confirm the project compiles cleanly (`./gradlew assembleDebug` / `dotnet build`).
   - Verify no signing passwords, tokens, or `.jks` files are tracked by Git (`git status`).
   - Confirm startup check, manual check button, `update.json`, and `.github/workflows/release.yml` all reference the exact same `<owner>/<repo>` and artifact naming convention.
