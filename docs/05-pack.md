# Step 5: Repack the .asar

Pack `work/` into a new archive:

```bash
mkdir -p dist/
npx @electron/asar pack work/ dist/app.asar
npx @electron/asar list dist/app.asar   # verify contents
```

## Checksum

Compute and save the SHA-256 checksum alongside the archive:

```bash
# macOS / Linux
shasum -a 256 dist/app.asar | awk '{print $1}' > dist/app.asar.sha256

# Windows (PowerShell)
(Get-FileHash dist\app.asar -Algorithm SHA256).Hash | Out-File -Encoding ascii dist\app.asar.sha256
```

To verify later:

```bash
# macOS / Linux
echo "$(cat dist/app.asar.sha256)  dist/app.asar" | shasum -a 256 -c

# Windows (PowerShell)
(Get-FileHash dist\app.asar -Algorithm SHA256).Hash -eq (Get-Content dist\app.asar.sha256).Trim()
```

## Deploy

`dist/app.asar` is gitignored. Copy it manually to the app's resources directory:

```bash
# Backup the original first
cp /path/to/app.asar /path/to/app.asar.bak

# Replace with your patched version
cp dist/app.asar /path/to/app.asar
```

The resources directory is typically:
- **macOS:** `/Applications/AppName.app/Contents/Resources/app.asar`
- **Linux:** `/opt/AppName/resources/app.asar`
- **Windows:** `C:\Program Files\AppName\resources\app.asar`
