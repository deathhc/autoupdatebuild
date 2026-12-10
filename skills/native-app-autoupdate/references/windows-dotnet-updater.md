# Windows Native Auto-Update Reference (C# / .NET & Other Native Stacks)

Default stack: **C# / .NET 8+ (WPF / WinUI 3 / WinForms / Avalonia)** published as a single-file portable `.exe` or installer (`.exe` / `.msi`).

## 1. Versioning in `.csproj`

Always set `<Version>` in the app `.csproj` so `AssemblyInformationalVersion` stays in sync with GitHub tags:

```xml
<PropertyGroup>
  <Version>1.0.0</Version>
  <AssemblyVersion>1.0.0.0</AssemblyVersion>
  <FileVersion>1.0.0.0</FileVersion>
  <IncludeSourceRevisionInInformationalVersion>false</IncludeSourceRevisionInInformationalVersion>
</PropertyGroup>
```

## 2. `AppUpdaterService.cs` (GitHub Releases API + `update.json` Fallback)

Handles both **portable single-file `.exe`** (atomic swap via detached PowerShell script) and **installer `.exe`/`.msi`**.

```csharp
using System.Diagnostics;
using System.IO;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Reflection;
using System.Security.Cryptography;
using System.Text.Json;

namespace MyApp.Services;

public sealed record ReleaseUpdateInfo(
    string VersionName,
    string Changelog,
    string DownloadUrl,
    string FileName,
    long SizeBytes,
    string ReleasePageUrl,
    string? ExpectedSha256 = null
);

public sealed class AppUpdaterService
{
    private readonly string _owner;
    private readonly string _repo;
    private readonly HttpClient _http;

    public AppUpdaterService(string owner, string repo)
    {
        _owner = owner;
        _repo = repo;
        _http = new HttpClient { Timeout = TimeSpan.FromSeconds(15) };
        _http.DefaultRequestHeaders.UserAgent.Add(
            new ProductInfoHeaderValue(_repo, GetCurrentVersion()));
    }

    public static string GetCurrentVersion()
    {
        var asm = Assembly.GetEntryAssembly() ?? Assembly.GetExecutingAssembly();
        var infoVer = asm.GetCustomAttribute<AssemblyInformationalVersionAttribute>()?.InformationalVersion;
        var raw = !string.IsNullOrWhiteSpace(infoVer)
            ? infoVer.Split('+')[0]
            : asm.GetName().Version?.ToString(3) ?? "1.0.0";
        return raw.TrimStart('v', 'V');
    }

    public async Task<ReleaseUpdateInfo?> CheckForUpdateAsync(CancellationToken ct = default)
    {
        var current = GetCurrentVersion();
        var candidate = await FetchFromGitHubApiAsync(ct) ?? await FetchFromUpdateJsonAsync(ct);
        if (candidate is null) return null;
        return IsNewerVersion(candidate.VersionName, current) ? candidate : null;
    }

    private async Task<ReleaseUpdateInfo?> FetchFromGitHubApiAsync(CancellationToken ct)
    {
        try
        {
            using var req = new HttpRequestMessage(
                HttpMethod.Get,
                $"https://api.github.com/repos/{_owner}/{_repo}/releases/latest");
            req.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/vnd.github+json"));

            using var resp = await _http.SendAsync(req, ct);
            if (!resp.IsSuccessStatusCode) return null;

            using var doc = JsonDocument.Parse(await resp.Content.ReadAsStringAsync(ct));
            var root = doc.RootElement;

            var tag = root.GetProperty("tag_name").GetString()?.Trim().TrimStart('v', 'V') ?? "";
            if (string.IsNullOrWhiteSpace(tag)) return null;

            var body = root.TryGetProperty("body", out var b) ? b.GetString()?.Trim() : null;
            var htmlUrl = root.TryGetProperty("html_url", out var h)
                ? h.GetString()
                : $"https://github.com/{_owner}/{_repo}/releases/latest";

            if (!root.TryGetProperty("assets", out var assets)) return null;

            foreach (var asset in assets.EnumerateArray())
            {
                var name = asset.GetProperty("name").GetString() ?? "";
                if (name.EndsWith(".exe", StringComparison.OrdinalIgnoreCase) ||
                    name.EndsWith(".msi", StringComparison.OrdinalIgnoreCase))
                {
                    var url = asset.GetProperty("browser_download_url").GetString() ?? "";
                    var size = asset.TryGetProperty("size", out var s) ? s.GetInt64() : 0L;
                    if (!string.IsNullOrWhiteSpace(url))
                    {
                        return new ReleaseUpdateInfo(
                            tag,
                            string.IsNullOrWhiteSpace(body) ? "Pembaruan performa dan perbaikan terbaru." : body,
                            url,
                            name,
                            size,
                            htmlUrl ?? $"https://github.com/{_owner}/{_repo}/releases/latest");
                    }
                }
            }
            return null;
        }
        catch
        {
            return null;
        }
    }

    private async Task<ReleaseUpdateInfo?> FetchFromUpdateJsonAsync(CancellationToken ct)
    {
        try
        {
            var url = $"https://raw.githubusercontent.com/{_owner}/{_repo}/main/update.json";
            using var resp = await _http.GetAsync(url, ct);
            if (!resp.IsSuccessStatusCode) return null;

            using var doc = JsonDocument.Parse(await resp.Content.ReadAsStringAsync(ct));
            var root = doc.RootElement;

            var ver = root.TryGetProperty("versionName", out var v)
                ? v.GetString()?.Trim().TrimStart('v', 'V') ?? ""
                : "";
            var dlUrl = root.TryGetProperty("windowsUrl", out var w) ? w.GetString() :
                        root.TryGetProperty("downloadUrl", out var d) ? d.GetString() : null;
            if (string.IsNullOrWhiteSpace(ver) || string.IsNullOrWhiteSpace(dlUrl)) return null;

            var changelog = root.TryGetProperty("changelog", out var c)
                ? c.GetString()?.Trim()
                : "Pembaruan versi terbaru tersedia.";
            var sha256 = root.TryGetProperty("sha256", out var sh) ? sh.GetString()?.Trim() : null;
            var fileName = Path.GetFileName(new Uri(dlUrl).AbsolutePath);

            return new ReleaseUpdateInfo(
                ver,
                string.IsNullOrWhiteSpace(changelog) ? "Pembaruan versi terbaru tersedia." : changelog,
                dlUrl,
                string.IsNullOrWhiteSpace(fileName) ? $"{_repo}-v{ver}.exe" : fileName,
                0L,
                $"https://github.com/{_owner}/{_repo}/releases/latest",
                sha256);
        }
        catch
        {
            return null;
        }
    }

    public async Task<string> DownloadUpdateAsync(
        ReleaseUpdateInfo info,
        IProgress<(long Downloaded, long Total)>? progress = null,
        CancellationToken ct = default)
    {
        var updatesDir = Path.Combine(Path.GetTempPath(), _repo, "updates");
        Directory.CreateDirectory(updatesDir);
        foreach (var old in Directory.GetFiles(updatesDir))
        {
            try { File.Delete(old); } catch { /* ignore locked old files */ }
        }

        var safeName = string.Concat(info.FileName.Select(ch =>
            char.IsLetterOrDigit(ch) || ch is '.' or '_' or '-' ? ch : '_'));
        var targetPath = Path.Combine(updatesDir, safeName);

        using var downloadClient = new HttpClient { Timeout = TimeSpan.FromMinutes(10) };
        downloadClient.DefaultRequestHeaders.UserAgent.Add(
            new ProductInfoHeaderValue(_repo, GetCurrentVersion()));

        using var resp = await downloadClient.GetAsync(
            info.DownloadUrl, HttpCompletionOption.ResponseHeadersRead, ct);
        resp.EnsureSuccessStatusCode();

        var total = resp.Content.Headers.ContentLength ?? info.SizeBytes;
        await using var input = await resp.Content.ReadAsStreamAsync(ct);
        await using var output = File.Create(targetPath);

        var buffer = new byte[32 * 1024];
        long downloaded = 0;
        int read;
        var lastReport = Environment.TickCount64;
        while ((read = await input.ReadAsync(buffer, ct)) > 0)
        {
            await output.WriteAsync(buffer.AsMemory(0, read), ct);
            downloaded += read;
            var now = Environment.TickCount64;
            if (now - lastReport >= 120)
            {
                lastReport = now;
                progress?.Report((downloaded, total));
            }
        }
        progress?.Report((downloaded, Math.Max(total, downloaded)));
        await output.FlushAsync(ct);
        output.Close();

        if (!string.IsNullOrWhiteSpace(info.ExpectedSha256))
        {
            await using var verifyStream = File.OpenRead(targetPath);
            var hash = Convert.ToHexString(await SHA256.HashDataAsync(verifyStream, ct));
            if (!hash.Equals(info.ExpectedSha256.Trim(), StringComparison.OrdinalIgnoreCase))
            {
                File.Delete(targetPath);
                throw new InvalidOperationException("Verifikasi SHA-256 gagal. File unduhan mungkin rusak.");
            }
        }

        return targetPath;
    }

    /// <summary>
    /// Installs the downloaded update and requests the caller to exit the current app.
    /// Set isInstaller = true for setup/MSI packages; false for portable single-file .exe.
    /// </summary>
    public void ApplyUpdateAndRestart(string downloadedFilePath, bool isInstaller = false)
    {
        if (isInstaller || downloadedFilePath.EndsWith(".msi", StringComparison.OrdinalIgnoreCase))
        {
            Process.Start(new ProcessStartInfo
            {
                FileName = downloadedFilePath,
                UseShellExecute = true
            });
            return;
        }

        var currentExe = Environment.ProcessPath
            ?? throw new InvalidOperationException("Tidak dapat mendeteksi path executable saat ini.");
        var pid = Environment.ProcessId;
        var scriptPath = Path.Combine(Path.GetTempPath(), $"{_repo}_apply_update.ps1");

        var escapedCurrent = currentExe.Replace("'", "''");
        var escapedNew = downloadedFilePath.Replace("'", "''");
        var escapedBackup = (currentExe + ".bak").Replace("'", "''");

        var script = $@"
$ErrorActionPreference = 'Stop'
$pidToWait = {pid}
while (Get-Process -Id $pidToWait -ErrorAction SilentlyContinue) {{
    Start-Sleep -Milliseconds 300
}}
Start-Sleep -Milliseconds 400
if (Test-Path '{escapedBackup}') {{ Remove-Item '{escapedBackup}' -Force -ErrorAction SilentlyContinue }}
Move-Item -Path '{escapedCurrent}' -Destination '{escapedBackup}' -Force
try {{
    Copy-Item -Path '{escapedNew}' -Destination '{escapedCurrent}' -Force
    Start-Process -FilePath '{escapedCurrent}'
    Remove-Item -Path '{escapedBackup}' -Force -ErrorAction SilentlyContinue
}} catch {{
    if (Test-Path '{escapedBackup}') {{
        Move-Item -Path '{escapedBackup}' -Destination '{escapedCurrent}' -Force
    }}
    throw
}} finally {{
    Remove-Item -Path '{escapedNew}' -Force -ErrorAction SilentlyContinue
    Remove-Item -Path $MyInvocation.MyCommand.Path -Force -ErrorAction SilentlyContinue
}}
";
        File.WriteAllText(scriptPath, script);

        Process.Start(new ProcessStartInfo
        {
            FileName = "powershell.exe",
            Arguments = $"-NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File \"{scriptPath}\"",
            UseShellExecute = false,
            CreateNoWindow = true
        });
    }

    public static bool IsNewerVersion(string remote, string current)
    {
        static int[] Parse(string v) => v.TrimStart('v', 'V')
            .Split('.')
            .Select(p => int.TryParse(new string(p.TakeWhile(char.IsDigit).ToArray()), out var n) ? n : 0)
            .ToArray();

        var r = Parse(remote);
        var c = Parse(current);
        var len = Math.Max(r.Length, c.Length);
        for (int i = 0; i < len; i++)
        {
            var rv = i < r.Length ? r[i] : 0;
            var cv = i < c.Length ? c[i] : 0;
            if (rv != cv) return rv > cv;
        }
        return false;
    }
}
```

## 3. UI Integration (WPF / WinUI 3)

- Trigger `CheckForUpdateAsync()` silently on `MainWindow.Loaded` (catch & ignore offline errors).
- Add a **"Cek Pembaruan"** button in the header/toolbar or About menu.
- Show an Update dialog (`UpdateWindow` / `ContentDialog`) displaying `vCurrent → vNew`, changelog, `ProgressBar`, **"Unduh & Pasang"**, **"Buka di Browser"**, and **"Nanti"**.
- After `ApplyUpdateAndRestart(...)`, call `Application.Current.Shutdown()` cleanly so the helper script can swap the executable immediately.

## 4. Adapting to Other Windows Native Stacks

- **Tauri (Rust):** Use `@tauri-apps/plugin-updater` pointed at GitHub Releases `latest.json` (plus `tauri-action` in GitHub Actions) OR implement the same dual-source check in Rust (`reqwest` + `semver`) with the PowerShell swap script for portable binaries.
- **C++ (Win32 / Qt):** Use `WinHTTP` / `QNetworkAccessManager` against the same endpoints and invoke the same detached PowerShell swap script or installer `.exe`.
- **Python (PyQt / PySide + PyInstaller `--onefile`):** Use `urllib.request`/`requests`, check `sys.frozen`, download to `tempfile.gettempdir()`, and swap `sys.executable` via the same detached PowerShell script before `sys.exit(0)`.
- **Advanced .NET Delta Updates:** If the user specifically asks for installer + delta updates, use **Velopack** (`Velopack.Sources.GithubSource`) which natively reads GitHub Releases.
