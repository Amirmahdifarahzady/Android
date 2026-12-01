# Android Persistent Runner

A four-hour Android Google Play emulator session on GitHub Actions, exposed through noVNC and resumed from an encrypted GitHub Release snapshot.

## Security requirements

This repository **must be private**. Emulator snapshots can contain Google account sessions, app data, browser cookies, and other personal information. The workflow refuses to start while the repository is public.

Before the first run, make the repository private and add these Actions repository secrets:

- `VNC_PASSWORD`: VNC password (at least 8 characters; classic VNC authentication uses only the first 8).
- `SNAPSHOT_ENCRYPTION_KEY`: a long, unique passphrase used to encrypt the complete snapshot with GPG/AES-256. Keep a backup; losing it makes the saved state unrecoverable.

The workflow uses a temporary Cloudflare Quick Tunnel. The tunnel URL is printed in the Actions log. Anyone who obtains that URL still needs the VNC password.

## Start

1. Open **Settings → General → Danger Zone → Change visibility → Private**.
2. Open **Settings → Secrets and variables → Actions → New repository secret** and add both secrets above.
3. Open **Actions → Android Persistent Session → Run workflow**.
4. Leave `session_minutes` at `240` for a four-hour session.
5. Open the run log and find the temporary noVNC URL. Open it in a browser and enter the VNC password.

The first run downloads the latest stable Android Google Play x86_64 system image available from the Android SDK stable channel and creates a Pixel virtual device. Later runs restore the latest successfully uploaded encrypted snapshot.

## Persistence behavior

- Android user data and the virtual SD card are included in the snapshot.
- The emulator is gracefully shut down before the snapshot is created.
- The new encrypted asset is uploaded and verified before older snapshot assets are deleted.
- A failed save or upload does not intentionally delete the previous snapshot.
- The snapshot is stored as a versioned asset in the `android-state` GitHub Release.
- The snapshot is encrypted before upload. The encryption passphrase is never written to the repository.
- Runtime RAM, open processes, and the exact live screen are not persisted; the next run performs a cold boot with saved disk data.

## Important limits

A GitHub-hosted job has a six-hour hard execution ceiling. The workflow reserves up to four hours for the interactive session and uses the remaining time for setup and snapshot work. GitHub-hosted runners are ephemeral: the VNC session ends when the job ends.

GitHub Release assets have a per-file size limit. If the encrypted snapshot exceeds GitHub's current asset limit, the upload fails and the previous asset is retained.

## Troubleshooting

- **Repository must be private**: change visibility to Private, then rerun.
- **Missing secrets**: add both required Actions secrets.
- **No `/dev/kvm`**: the runner cannot provide hardware acceleration; the workflow stops rather than silently running an unusably slow emulator.
- **Snapshot decryption fails**: verify that `SNAPSHOT_ENCRYPTION_KEY` is exactly the same as the key used when the snapshot was saved.
- **NoVNC URL missing**: inspect the `Start secure VNC and tunnel` step. The session may not have reached the ready state.

## Data handling

Treat the release snapshot like a full backup of your Android phone. Keep this repository private, do not share the Actions logs, and rotate Google/app credentials if you ever suspect the tunnel or repository was exposed.
