# Native App Auto-Update & GitHub Release Plugin

Antigravity global plugin that automatically ensures every **Android** and **Windows native** application you create includes:

- **Always-On Rule (`rules/AGENTS.md`)**: Automatically active in every workspace without manually calling any skill.
- **Technical Blueprint (`skills/native-app-autoupdate/SKILL.md`)**:
  - In-app auto-update via **GitHub Releases API** with automatic **`update.json` fallback** (rate-limit proof).
  - Startup check + manual "Cek Pembaruan" button + progress dialog + safe installer flow.
  - Preconfigured **GitHub Actions** (`.github/workflows/release.yml`) to auto-build and publish releases whenever a `v*` tag is pushed.
  - Clean Git & GitHub upload workflow (default owner: `deathhc`, public repo).

## Install on Another Machine

Clone directly into your Antigravity global plugins directory:

### Windows (PowerShell)
```powershell
git clone https://github.com/deathhc/native-app-autoupdate.git "$HOME\.gemini\config\plugins\native-app-autoupdate"
```

### macOS / Linux
```bash
git clone https://github.com/deathhc/native-app-autoupdate.git "$HOME/.gemini/config/plugins/native-app-autoupdate"
```

## Updating

```powershell
git -C "$HOME\.gemini\config\plugins\native-app-autoupdate" pull
```
