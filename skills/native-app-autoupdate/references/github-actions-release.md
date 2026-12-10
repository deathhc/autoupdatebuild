# GitHub Releases, `update.json`, & CI/CD Workflows Reference

## 1. Root `update.json` Schema (Fallback Source)

Place `update.json` at the root of the repository and keep it updated on every release so apps still detect updates even when the GitHub Releases API is rate-limited.

### Android Project
```json
{
  "versionCode": 1,
  "versionName": "1.0.0",
  "apkUrl": "https://github.com/deathhc/<repo-slug>/releases/latest/download/<AppName>-v1.0.0.apk",
  "changelog": "Rilis awal v1.0.0 lengkap dengan fitur Auto-Update dari GitHub Releases."
}
```

### Windows Native Project
```json
{
  "versionName": "1.0.0",
  "windowsUrl": "https://github.com/deathhc/<repo-slug>/releases/latest/download/<AppName>-v1.0.0-win-x64.exe",
  "sha256": "",
  "changelog": "Rilis awal v1.0.0 lengkap dengan fitur Auto-Update dari GitHub Releases."
}
```

---

## 2. GitHub Actions: Android Release Workflow

Save as `.github/workflows/release.yml`:

```yaml
name: Build & Release Android APK

on:
  push:
    tags:
      - 'v*'
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build-and-release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Decode release keystore (if configured)
        if: ${{ secrets.ANDROID_KEYSTORE_BASE64 != '' }}
        env:
          ANDROID_KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
        run: |
          echo "$ANDROID_KEYSTORE_BASE64" | base64 --decode > release.keystore

      - name: Build Release APK
        env:
          ANDROID_KEYSTORE_PATH: release.keystore
          ANDROID_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          ANDROID_KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
          ANDROID_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
        run: |
          chmod +x gradlew
          ./gradlew assembleRelease

      - name: Rename APK artifact
        run: |
          TAG="${GITHUB_REF_NAME:-v1.0.0}"
          APK_SRC=$(find app/build/outputs/apk/release -name "*.apk" | head -n 1)
          mkdir -p release-assets
          cp "$APK_SRC" "release-assets/<AppName>-${TAG}.apk"

      - name: Publish GitHub Release
        if: startsWith(github.ref, 'refs/tags/v')
        uses: softprops/action-gh-release@v2
        with:
          generate_release_notes: true
          files: |
            release-assets/*.apk
```

> **Signing Secrets Reminder:** To sign release APKs in GitHub Actions, encode your `.jks` file with PowerShell:
> `[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.jks")) | Set-Clipboard`
> and add `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and `ANDROID_KEY_PASSWORD` under **Repo Settings → Secrets and variables → Actions**.

---

## 3. GitHub Actions: Windows Native (.NET) Release Workflow

Save as `.github/workflows/release.yml`:

```yaml
name: Build & Release Windows App

on:
  push:
    tags:
      - 'v*'
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build-and-release:
    runs-on: windows-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      - name: Publish single-file Windows x64 executable
        shell: pwsh
        run: |
          $tag = if ($env:GITHUB_REF_NAME -match '^v') { $env:GITHUB_REF_NAME } else { 'v1.0.0' }
          $ver = $tag.TrimStart('v', 'V')
          dotnet publish "<AppProject>/<AppProject>.csproj" `
            -c Release `
            -r win-x64 `
            --self-contained true `
            -p:PublishSingleFile=true `
            -p:IncludeNativeLibrariesForSelfExtract=true `
            -p:Version=$ver `
            -o publish-out

          New-Item -ItemType Directory -Force -Path release-assets | Out-Null
          $exe = Get-ChildItem publish-out -Filter "*.exe" | Select-Object -First 1
          $dest = "release-assets/<AppName>-$tag-win-x64.exe"
          Copy-Item $exe.FullName $dest
          $hash = (Get-FileHash $dest -Algorithm SHA256).Hash
          "$hash  $(Split-Path $dest -Leaf)" | Out-File "release-assets/SHA256SUMS.txt" -Encoding ascii

      - name: Publish GitHub Release
        if: startsWith(github.ref, 'refs/tags/v')
        uses: softprops/action-gh-release@v2
        with:
          generate_release_notes: true
          files: |
            release-assets/*.exe
            release-assets/SHA256SUMS.txt
```

---

## 4. Standard GitHub Upload & Release Steps

Every new project should finish with Git initialized and ready to push (or pushed immediately if the remote exists):

```powershell
# 1. Initialize & commit
git init -b main
git add .
git commit -m "feat: initial app with GitHub Releases auto-update and CI release workflow"

# 2. Connect remote (default owner: deathhc)
git remote add origin https://github.com/deathhc/<repo-slug>.git
git push -u origin main

# 3. Trigger automated GitHub Release build
git tag v1.0.0
git push origin v1.0.0
```

### Checklist Before Releasing a New Version (`vX.Y.Z`)
1. Bump version in `app/build.gradle.kts` (`versionCode` + `versionName`) or `.csproj` (`<Version>`).
2. Update `update.json` (`versionName`, download URL, and `changelog`).
3. Commit and push to `main`.
4. Tag and push `vX.Y.Z` → GitHub Actions automatically builds and publishes the Release!
