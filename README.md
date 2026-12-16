# Twitch Clipper Pro — updates

This repository hosts the in-app updates of Twitch Clipper Pro. Each **Release** holds:
- the signed Windows installer;
- the macOS archive, when that release includes a Mac update;
- their `.sig` signatures;
- `latest.json` and `SHA256SUMS.txt`.

Installed apps check `releases/latest/download/latest.json`. An update is installed only if its signature matches the key built into the app.

Releases are created by the owner's `PUBLISH_UPDATE.ps1`. It pushes to a temporary `upload/v<version>` branch, and the workflow in `.github/workflows/publish-release.yml` turns that branch into a release. Do not push to `main` to publish.
