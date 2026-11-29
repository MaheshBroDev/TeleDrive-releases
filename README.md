# TeleDrive releases

Public downloads for **TeleDrive**, the Telegram-backed unlimited cloud drive. The application
source is private; this repository contains release notes and built artifacts only.

## Downloads

See the [latest release](https://github.com/MaheshBroDev/TeleDrive-releases/releases/latest).

Each release carries:

| Asset | What it is |
|---|---|
| `teledrive-<version>-image.tar.gz` | Production container image, for `docker load` |
| `teledrive-<version>-cli.tar.gz` | Zero-dependency command-line client |
| `SHA256SUMS` | Checksums for both |

## Container image

The release carries the image as `teledrive-<version>-image.tar.gz` for `docker load`. The release
workflow also targets `ghcr.io/maheshbrodev/teledrive` once GitHub Actions is available.

## Run it

```bash
docker load < teledrive-<version>-image.tar.gz

cat > .env <<'ENV'
TELEGRAM_BOT_TOKEN=...
TELEGRAM_BOT_USERNAME=...
TELEGRAM_STORAGE_CHAT_ID=...
SESSION_SECRET=...
ORIGIN=https://drive.example.com
ENV

docker run -d --name teledrive -p 3000:3000 \
  -v teledrive-data:/data --env-file .env \
  teledrive:<version>
```

Without Telegram credentials the app starts in demo storage mode.

## Verify

```bash
sha256sum -c SHA256SUMS
```

No source archives are published here.
