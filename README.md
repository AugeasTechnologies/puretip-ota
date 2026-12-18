# puretip-ota

Puretip One — OTA update channel. Public distribution channel for the **Puretip One** station
tablet app (compiled APK + update manifest). The application **source is private**; this repo
holds only the signed, released artifacts so tablets can self-update over HTTPS.

## Status

Live update channel, read by installed tablets. Default branch: `main`. File names and paths
here are fetched by address, so nothing is renamed or moved.

## Layout

- `latest.json` — the update manifest the app polls.
- Releases — each `PuretipOne-vX.YY.apk` (signed with the IonField/Augeas release key). The APKs
  are attached to the GitHub Releases of this repo, which is where `latest.json` points, and
  copies are kept in the repository root.

Tablets read `latest.json` and, if a newer `versionCode` is published (and the tablet is in
`targets`, or `targets` is omitted = all), download and install it. See the integration docs
in the main project for batch vs individual roll-out.

## Build and run

Nothing is built in this repository. The APKs are built from the private source repository.

## Release

Manual: the new APK is published as a GitHub Release and `latest.json` is updated to its
`versionCode`, `versionName`, `apkUrl` and `sha256`. There is no workflow in this repository.

## Related repositories

| Repository | What it is |
|---|---|
| `puretip-one-app` | Puretip One Android app and API (private; source of the APKs) |
| `puretip-one` | Release portal page that reads this channel (private) |
| `IFS-ota` | Public update channel of the IFS Control Suite |

## Ownership

Binaries and manifests published by Augeas Technologies. Source is private.
Contact: info@augeastechnologies.com

© IonField Systems · built by Augeas Technologies.
