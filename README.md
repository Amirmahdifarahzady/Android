# Android Persistent Runner

A four-hour Android Google Play emulator session on GitHub Actions, exposed through noVNC and resumed from an encrypted GitHub Release snapshot.

## Security requirements

This repository may be **Public**. Source code and workflow logs are public, but Android snapshots are encrypted with GPG using AES-256 before upload. Large snapshots are split into numbered encrypted parts; a small manifest containing only part names, sizes, and checksums is uploaded last as the completion marker. The noVNC endpoint is additionally protected by an HTTP Basic Authentication gate and VNC password authentication.

Before the first run, choose Public or Private visibility and add these Actions repository secrets. A Public repository exposes the encrypted release asset and workflow logs, but not the Android data without the encryption passphrase:

- `VNC_PASSWORD`: a strong unique password (at least 20 characters recommended). It protects the noVNC web endpoint with bcrypt-backed HTTP Basic Authentication and also protects the VNC connection (classic VNC authentication uses only the first 8 characters, so the web gate is the stronger layer).
- `SNAPSHOT_ENCRYPTION_KEY`: a unique random passphrase of at least 24 characters used to encrypt the complete snapshot with GPG/AES-256. Keep a secure backup; losing it makes the saved state unrecoverable.

The workflow uses a temporary Cloudflare Quick Tunnel. The tunnel URL is printed in the Actions log. Anyone who obtains that URL still needs the VNC password.

## Start

1. Keep the repository Public if that is your preference. Release snapshot assets are encrypted before upload.
2. Open **Settings → Secrets and variables → Actions → New repository secret** and add both secrets above.
3. Open **Actions → Android Persistent Session → Run workflow**.
4. Leave `session_minutes` at `240` for a four-hour session.
5. Open the run summary and follow the temporary noVNC URL. The browser asks for HTTP Basic Authentication (`android` / your `VNC_PASSWORD`); the VNC client then uses the same password.

The first run downloads the latest stable Android Google Play x86_64 system image available from the Android SDK stable channel and creates an Android virtual device. Later runs restore the latest successfully uploaded encrypted snapshot.

## Persistence behavior

- Android user data and the virtual SD card are included in the snapshot.
- The ADB host keypair is also stored inside the encrypted snapshot so later runners retain the authorization needed to reconnect.
- The emulator is gracefully shut down before the snapshot is created.
- All numbered encrypted parts are uploaded and verified before the manifest is uploaded. The manifest is the completion marker for a usable snapshot.
- Restore verifies every part's size and SHA-256 checksum before reassembling and decrypting the snapshot.
- Older snapshot assets are deleted only after the new parts and manifest have been verified. A failed or partial upload leaves the previous complete snapshot intact.
- The snapshot parts and manifest are stored as versioned assets in the `android-state` GitHub Release.
- The snapshot is encrypted before upload. The encryption passphrase is never written to the repository.
- Runtime RAM, open processes, and the exact live screen are not persisted; the next run performs a cold boot with saved disk data.

## Important limits

A GitHub-hosted job has a six-hour hard execution ceiling. The workflow reserves up to four hours for the interactive session and uses the remaining time for setup and snapshot work. GitHub-hosted runners are ephemeral: the VNC session ends when the job ends.

GitHub Release assets have a per-file size limit of 2 GiB. Encrypted snapshots are split into 1,800 MiB parts so each uploaded file remains below that limit.

## Troubleshooting

- **Missing secrets**: add both required Actions secrets.
- **No `/dev/kvm`**: the runner cannot provide hardware acceleration; the workflow stops rather than silently running an unusably slow emulator.
- **Snapshot decryption fails**: verify that `SNAPSHOT_ENCRYPTION_KEY` is exactly the same as the key used when the snapshot was saved.
- **noVNC URL missing**: inspect the `Start desktop, emulator, VNC and noVNC` step and its emulator, Nginx, websockify, and Cloudflare Tunnel logs. The session may not have reached the ready state.

## Data handling

Treat the release snapshot like a full backup of your Android phone. Keep both secrets private, never commit them, and do not share the encryption passphrase. The temporary tunnel URL is visible in public workflow logs, but it is protected by the HTTP Basic Authentication gate. Rotate Google/app credentials if you ever suspect the live session was accessed by someone else.
