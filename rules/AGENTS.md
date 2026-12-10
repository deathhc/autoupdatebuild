# Native App Auto-Update & GitHub Release Standards

Whenever the user creates, scaffolds, or prepares a release for any **Android** or **Windows native** desktop application, these rules apply automatically without requiring the user to invoke any skill manually:

1. **Automatically load and follow the `native-app-autoupdate` skill.**
   Read `skills/native-app-autoupdate/SKILL.md` and its relevant platform reference before implementing the app's updater or release pipeline.

2. **Mandatory In-App Auto-Update (GitHub Releases + Fallback):**
   - Every Android and Windows native application MUST include an in-app auto-update feature out of the box.
   - Check `https://api.github.com/repos/<owner>/<repo>/releases/latest` first, and automatically fall back to `https://raw.githubusercontent.com/<owner>/<repo>/main/update.json` if the GitHub API is rate-limited.
   - Support silent update checks on app startup AND a manual **"Cek Pembaruan" / "Check for Updates"** action in the UI.
   - Show current version vs. new version, release changelog, download progress bar, error handling, an "Open in Browser" fallback, and safe in-app installation (Android `FileProvider` + `REQUEST_INSTALL_PACKAGES`; Windows installer launch or atomic self-replace for portable `.exe`).

3. **Mandatory GitHub Repository & Automated Release Pipeline:**
   - Default GitHub owner is `deathhc` with **Public** repositories (unless the user specifies another owner or visibility).
   - Always initialize Git (`git init -b main`), create a clean `.gitignore`, include a synced root `update.json`, and configure `.github/workflows/release.yml` triggered on pushing version tags (`v*`).
   - Always guide or execute pushing the project to GitHub (`origin`) as part of completing the project setup.
   - **Security:** Never hardcode or commit signing keystores (`*.jks`, `*.keystore`), keystore passwords, or personal access tokens. Load signing credentials from environment variables, `local.properties`, or GitHub Actions Secrets.

4. **Platform Stack Defaults (Flexible):**
   - **Android default:** Kotlin + Jetpack Compose + Material 3 + Gradle Kotlin DSL (`.kts`) with `BuildConfig` enabled (matching the user's existing projects). If the user asks for Flutter, React Native, or another stack, apply the same auto-update and GitHub release contract to that stack.
   - **Windows Native default:** C# / .NET (WPF / WinUI 3) unless the user asks for C++, Rust/Tauri, Python, or another native stack; adapt the updater and `release.yml` workflow to match the chosen stack.
