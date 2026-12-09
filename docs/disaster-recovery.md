# Restore Thumbo on replacement hardware

This repository documents the installation. A clone does **not** restore private agent workspaces, sessions, credentials, or databases. Use the private OpenClaw backup on the EMERGENCY USB drive as the recovery source. Keep the original drive unchanged while testing.

1. On a trusted replacement Linux system, copy the `openclaw-interim-20261202/backup.ext4` image to a disk with enough free space. Mount the copy read-only (ext4, `ro,noload,loop`) and locate the dated `openclaw-backup.tar.gz` archive in its root. Allow separate space for extraction.
2. Start with the matching OpenClaw version (the December 8 installation used `2026.11.10-beta.1`). Keep the gateway and outbound integrations stopped. Set `ARCHIVE` to the exact archive path and `STAGING` to a new private directory path on a Linux filesystem.

   ```sh
   umask 077
   openclaw backup verify "$ARCHIVE" && openclaw backup restore "$ARCHIVE" --target "$STAGING"
   ```

3. Inspect the restore report, skipped paths, and staged config, agent roots, workspaces and databases before activation. If PostgreSQL import is required, use an isolated replacement database and the restore command's `--postgres-connection-env` option; do not point it at a live database during rehearsal.
4. Follow the restore report to place state under the intended service account, checking ownership and permissions. Reconnect credentials that are unavailable on the replacement machine. With outbound routes disabled, compare configured agents and workspaces and test a local conversation. Enable routes and schedules only after confirming the old host is offline.

Archive verification is an integrity check, not a successful boot or restore rehearsal. Keep credentials, raw archives and private memory out of this repository.
