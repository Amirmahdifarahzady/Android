# Android Persistent Runner

A four-hour Android Google Play emulator session on GitHub Actions, exposed through noVNC and resumed from an encrypted GitHub Release snapshot.

## Security requirements

This repository may be **Public**. Source code and workflow logs are public, but Android snapshots are encrypted with GPG using AES-256 before upload. Large snapshots are split into numbered encrypted parts; a small manifest containing only part names, sizes, and checksums is uploaded last as the completion marker. The noVNC endpoint uses VNC password authentication only; no username or browser HTTP login is required. WebSocket traffic is explicitly proxied through Nginx.

Before the first run, choose Public or Private visibility and add these Actions repository secrets. A Public repository exposes the encrypted release asset and workflow logs, but not the Android data without the encryption passphrase:

- `VNC_PASSWORD`: exactly 8 printable ASCII characters. Classic VNC authentication accepts only 8 characters; this password is entered directly in noVNC. There is no username or separate browser login.
- `SNAPSHOT_ENCRYPTION_KEY`: a unique random passphrase of at least 24 characters used to encrypt the complete snapshot with GPG/AES-256. Keep a secure backup; losing it makes the saved state unrecoverable.

The workflow uses a temporary Cloudflare Quick Tunnel. The tunnel URL is printed in the Actions log. Anyone who obtains that URL still needs the VNC password.

## Start

1. Keep the repository Public if that is your preference. Release snapshot assets are encrypted before upload.
2. Open **Settings → Secrets and variables → Actions → New repository secret** and add both secrets above.
3. Open **Actions → Android Persistent Session → Run workflow**.
4. Leave `session_minutes` at `240` for a four-hour session.
5. Open the run summary and follow the temporary noVNC URL. Enter only the `VNC_PASSWORD` in the noVNC password prompt.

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
- **Emulator Qt/XCB startup failure**: the workflow installs the XCB cursor and Qt/X11 runtime libraries, waits for Xvfb display `:99`, and exits with the Xvfb log if the display is unavailable.
- **noVNC URL missing or `Failed to connect to server`**: inspect the `Start desktop, emulator, VNC and noVNC` step. It verifies Xvfb, the VNC listener on `5900`, the websockify HTTP service on `6080`, and an actual WebSocket upgrade through Nginx `/websockify` before starting the Cloudflare Tunnel. The VNC password is the only login credential; no username or browser HTTP login is used.

## Data handling

Treat the release snapshot like a full backup of your Android phone. Keep both secrets private, never commit them, and do not share the encryption passphrase. The temporary tunnel URL is visible in public workflow logs; access to the VNC session is protected by the VNC password. Rotate Google/app credentials if you ever suspect the live session was accessed by someone else.
