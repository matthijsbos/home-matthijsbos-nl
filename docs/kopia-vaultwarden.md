# Vaultwarden backup and restore

The NAS runs a daily external backup at 03:15 local time. It uses SQLite's
online backup API for `db.sqlite3`, copies the remaining Vaultwarden data
including attachments, Sends, configuration and keys, and uploads a Kopia
snapshot. The disposable icon cache, temporary files, SQLite WAL and shared
memory files are excluded. Failures are retried every five minutes.

The latest staging copy remains on the NAS in the root-owned
`kopia-client-vaultwarden` directory, readable by the dedicated backup group.
It contains sensitive data; the Kopia repository is encrypted. The database
backup is consistent, but files modified while the backup is running may not
match the exact database point in time.

To restore, first stop Vaultwarden and preserve the existing data directory.
Restore the desired `/source/vaultwarden` Kopia snapshot to a separate directory,
then replace the Vaultwarden data with the restored files. Do not retain an old
`db.sqlite3-wal` or `db.sqlite3-shm` alongside the restored database. Restore
ownership to the Vaultwarden user and group before starting the service.

See [Vaultwarden's backup guidance](https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault).
