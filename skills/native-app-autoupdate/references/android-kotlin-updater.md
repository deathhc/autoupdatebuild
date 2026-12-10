# Android Auto-Update Reference (Kotlin + Jetpack Compose)

Default stack matching the user's Android setup: **Kotlin + Jetpack Compose + Material 3 + Gradle Kotlin DSL (`build.gradle.kts`)**.

## 1. `app/build.gradle.kts` Configuration

Enable `buildConfig` and inject repository coordinates via `buildConfigField` so `AppUpdater` never hardcodes them. Never commit keystore passwords—load them from environment variables or `local.properties`.

```kotlin
import java.util.Properties

val localProps = Properties().apply {
    val file = rootProject.file("local.properties")
    if (file.exists()) file.inputStream().use { load(it) }
}

fun signingProp(envKey: String, localKey: String): String? =
    System.getenv(envKey)?.takeIf { it.isNotBlank() }
        ?: localProps.getProperty(localKey)?.takeIf { it.isNotBlank() }

android {
    defaultConfig {
        versionCode = 1
        versionName = "1.0.0"

        buildConfigField("String", "GITHUB_OWNER", "\"deathhc\"")
        buildConfigField("String", "GITHUB_REPO", "\"<repo-slug>\"")
    }

    signingConfigs {
        create("release") {
            val keystorePath = signingProp("ANDROID_KEYSTORE_PATH", "RELEASE_STORE_FILE")
            if (keystorePath != null) {
                storeFile = rootProject.file(keystorePath)
                storePassword = signingProp("ANDROID_KEYSTORE_PASSWORD", "RELEASE_STORE_PASSWORD")
                keyAlias = signingProp("ANDROID_KEY_ALIAS", "RELEASE_KEY_ALIAS")
                keyPassword = signingProp("ANDROID_KEY_PASSWORD", "RELEASE_KEY_PASSWORD")
            }
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            val releaseSign = signingConfigs.getByName("release")
            if (releaseSign.storeFile?.exists() == true) {
                signingConfig = releaseSign
            }
        }
    }

    buildFeatures {
        compose = true
        buildConfig = true
    }
}
```

## 2. `AndroidManifest.xml` & `res/xml/file_paths.xml`

Add required permissions and `FileProvider` inside `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />

<application ...>
    <provider
        android:name="androidx.core.content.FileProvider"
        android:authorities="${applicationId}.fileprovider"
        android:exported="false"
        android:grantUriPermissions="true">
        <meta-data
            android:name="android.support.FILE_PROVIDER_PATHS"
            android:resource="@xml/file_paths" />
    </provider>
</application>
```

`app/src/main/res/xml/file_paths.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <cache-path name="app_updates" path="updates/" />
</paths>
```

## 3. `AppUpdater.kt` (GitHub Releases API + `update.json` Fallback)

```kotlin
package com.example.app.update

import android.content.Context
import android.content.Intent
import android.net.Uri
import android.os.Build
import android.provider.Settings
import androidx.core.content.FileProvider
import com.example.app.BuildConfig
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import org.json.JSONObject
import java.io.File
import java.io.FileOutputStream
import java.net.HttpURLConnection
import java.net.URL

data class ReleaseUpdateInfo(
    val versionName: String,
    val changelog: String,
    val apkUrl: String,
    val apkFileName: String,
    val apkSizeBytes: Long,
    val releasePageUrl: String
)

object AppUpdater {

    private val repoOwner get() = BuildConfig.GITHUB_OWNER
    private val repoName get() = BuildConfig.GITHUB_REPO
    private val latestReleaseApi get() = "https://api.github.com/repos/$repoOwner/$repoName/releases/latest"
    private val fallbackUpdateJson get() = "https://raw.githubusercontent.com/$repoOwner/$repoName/main/update.json"
    private val releasesPage get() = "https://github.com/$repoOwner/$repoName/releases/latest"
    private val userAgent get() = "$repoName-Android/${BuildConfig.VERSION_NAME}"

    suspend fun checkForUpdate(): ReleaseUpdateInfo? = withContext(Dispatchers.IO) {
        val currentVersion = BuildConfig.VERSION_NAME
        val candidate = fetchFromGitHubApi() ?: fetchFromUpdateJson() ?: return@withContext null
        if (isNewerVersion(candidate.versionName, currentVersion)) candidate else null
    }

    private fun fetchFromGitHubApi(): ReleaseUpdateInfo? = runCatching {
        val conn = (URL(latestReleaseApi).openConnection() as HttpURLConnection).apply {
            requestMethod = "GET"
            connectTimeout = 8000
            readTimeout = 10000
            setRequestProperty("Accept", "application/vnd.github+json")
            setRequestProperty("User-Agent", userAgent)
        }
        try {
            if (conn.responseCode !in 200..299) return null
            val json = JSONObject(conn.inputStream.bufferedReader().use { it.readText() })
            val versionClean = json.optString("tag_name", "").removePrefix("v").removePrefix("V").trim()
            if (versionClean.isEmpty()) return null

            val changelog = json.optString("body", "").trim()
                .ifBlank { "Pembaruan performa dan perbaikan terbaru." }
            val htmlUrl = json.optString("html_url", releasesPage).ifBlank { releasesPage }

            val assets = json.optJSONArray("assets") ?: return null
            for (i in 0 until assets.length()) {
                val asset = assets.getJSONObject(i)
                val name = asset.optString("name", "")
                if (name.endsWith(".apk", ignoreCase = true)) {
                    val url = asset.optString("browser_download_url", "")
                    if (url.isNotBlank()) {
                        return ReleaseUpdateInfo(
                            versionName = versionClean,
                            changelog = changelog,
                            apkUrl = url,
                            apkFileName = name,
                            apkSizeBytes = asset.optLong("size", 0L),
                            releasePageUrl = htmlUrl
                        )
                    }
                }
            }
            null
        } finally {
            conn.disconnect()
        }
    }.getOrNull()

    private fun fetchFromUpdateJson(): ReleaseUpdateInfo? = runCatching {
        val conn = (URL(fallbackUpdateJson).openConnection() as HttpURLConnection).apply {
            requestMethod = "GET"
            connectTimeout = 8000
            readTimeout = 10000
            setRequestProperty("User-Agent", userAgent)
        }
        try {
            if (conn.responseCode !in 200..299) return null
            val json = JSONObject(conn.inputStream.bufferedReader().use { it.readText() })
            val versionClean = json.optString("versionName", "").removePrefix("v").removePrefix("V").trim()
            val apkUrl = json.optString("apkUrl", "").ifBlank { json.optString("downloadUrl", "") }.trim()
            if (versionClean.isEmpty() || apkUrl.isEmpty()) return null

            val changelog = json.optString("changelog", "").trim()
                .ifBlank { "Pembaruan versi terbaru tersedia." }
            val apkName = apkUrl.substringAfterLast('/').ifBlank { "$repoName-v$versionClean.apk" }

            ReleaseUpdateInfo(
                versionName = versionClean,
                changelog = changelog,
                apkUrl = apkUrl,
                apkFileName = apkName,
                apkSizeBytes = 0L,
                releasePageUrl = releasesPage
            )
        } finally {
            conn.disconnect()
        }
    }.getOrNull()

    suspend fun downloadApk(
        context: Context,
        info: ReleaseUpdateInfo,
        onProgress: (downloadedBytes: Long, totalBytes: Long) -> Unit
    ): File = withContext(Dispatchers.IO) {
        val updatesDir = File(context.cacheDir, "updates").apply { mkdirs() }
        updatesDir.listFiles()?.forEach { it.delete() }

        val safeName = info.apkFileName.replace(Regex("[^a-zA-Z0-9._-]"), "_")
        val outFile = File(updatesDir, safeName)

        var currentUrl = info.apkUrl
        var redirects = 0
        var conn: HttpURLConnection
        while (true) {
            conn = (URL(currentUrl).openConnection() as HttpURLConnection).apply {
                instanceFollowRedirects = true
                connectTimeout = 15000
                readTimeout = 30000
                setRequestProperty("User-Agent", userAgent)
            }
            val code = conn.responseCode
            if (code in listOf(301, 302, 303, 307, 308) && redirects < 6) {
                val loc = conn.getHeaderField("Location")
                conn.disconnect()
                if (loc.isNullOrBlank()) throw IllegalStateException("Redirect URL kosong")
                currentUrl = loc
                redirects++
            } else {
                break
            }
        }

        try {
            if (conn.responseCode !in 200..299) {
                throw IllegalStateException("Server mengembalikan kode ${conn.responseCode}")
            }
            val total = conn.contentLengthLong.let { if (it > 0L) it else info.apkSizeBytes }
            var downloaded = 0L
            conn.inputStream.use { input ->
                FileOutputStream(outFile).use { output ->
                    val buffer = ByteArray(16 * 1024)
                    var read: Int
                    var lastReport = 0L
                    while (input.read(buffer).also { read = it } != -1) {
                        output.write(buffer, 0, read)
                        downloaded += read
                        val now = System.currentTimeMillis()
                        if (now - lastReport >= 120L) {
                            lastReport = now
                            onProgress(downloaded, total)
                        }
                    }
                }
            }
            onProgress(downloaded, total.coerceAtLeast(downloaded))
            outFile
        } finally {
            conn.disconnect()
        }
    }

    fun canRequestPackageInstalls(context: Context): Boolean =
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            context.packageManager.canRequestPackageInstalls()
        } else true

    fun openUnknownSourcesSettings(context: Context) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val intent = Intent(
                Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES,
                Uri.parse("package:${context.packageName}")
            ).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            context.startActivity(intent)
        }
    }

    fun launchApkInstaller(context: Context, apkFile: File) {
        val contentUri = FileProvider.getUriForFile(
            context,
            "${context.packageName}.fileprovider",
            apkFile
        )
        val intent = Intent(Intent.ACTION_VIEW).apply {
            setDataAndType(contentUri, "application/vnd.android.package-archive")
            addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
            addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        }
        context.startActivity(intent)
    }

    internal fun isNewerVersion(remote: String, current: String): Boolean {
        val rParts = remote.removePrefix("v").removePrefix("V")
            .split(".").map { it.takeWhile(Char::isDigit).toIntOrNull() ?: 0 }
        val cParts = current.removePrefix("v").removePrefix("V")
            .split(".").map { it.takeWhile(Char::isDigit).toIntOrNull() ?: 0 }
        val maxLen = maxOf(rParts.size, cParts.size)
        for (i in 0 until maxLen) {
            val r = rParts.getOrElse(i) { 0 }
            val c = cParts.getOrElse(i) { 0 }
            if (r != c) return r > c
        }
        return false
    }
}
```

## 4. Compose UI Dialog & ViewModel Integration

- Expose an `UpdateUiState` in the app's `ViewModel` containing:
  - `availableUpdate: ReleaseUpdateInfo?`
  - `isChecking: Boolean`
  - `isDownloading: Boolean`, `downloadedBytes: Long`, `totalBytes: Long`
  - `downloadedApk: File?`, `needsInstallPermission: Boolean`, `errorMessage: String?`
- Trigger `checkForUpdate(silent = true)` in `init` (or `LaunchedEffect(Unit)`).
- Wire a manual **"Cek Pembaruan"** button in the home/settings screen that calls `checkForUpdate(silent = false)` and shows a snackbar if already up to date.
- When download finishes: if `AppUpdater.canRequestPackageInstalls(context)` is `true`, call `AppUpdater.launchApkInstaller(context, apkFile)` immediately; otherwise show a clear explanation banner + **"Buka Izin"** (`openUnknownSourcesSettings`) and **"Instal"** buttons.
- Always include a **"Browser"** fallback button opening `info.releasePageUrl` via `Intent(Intent.ACTION_VIEW, Uri.parse(info.releasePageUrl))`.

## 5. Adapting to Other Android Stacks

- **Flutter:** Use `package_info_plus` + `dio`/`http` against the exact same GitHub Releases API + `update.json` fallback, download to `getTemporaryDirectory()`, and launch install via `open_filex` (with `REQUEST_INSTALL_PACKAGES` + `FileProvider` in `AndroidManifest.xml`).
- **React Native / Expo:** For bare/prebuild APKs, query the same endpoints and download + install via `react-native-file-viewer` / native `FileProvider` module.
