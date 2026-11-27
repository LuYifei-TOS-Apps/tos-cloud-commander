# Cloud Commander on TOS privacy policy

The NAS administrator operates this self-hosted system and controls authorized users, the managed directory, passwords, logs and backups.

## Processing and storage

The service reads and changes files according to authenticated user operations. Data can include file names, contents, structure and metadata. TOS mounts managed content at `/files` from the app data directory. Setup creates a password in a mode-`0600` file in the separate `/config` mount. Docker logs can contain request paths, addresses, times and errors.

## Sharing and external services

The service sends requested files and metadata to authenticated users. The package uses local static assets and disables remote imports, configuration exports and Dropbox integration. The default network is HTTP and Basic authentication, so a TLS reverse proxy should protect traffic when users connect from outside a trusted network. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub for packages and images.

## Retention and data requests

Files remain until an authorized user or administrator deletes them. Downloads and backups are managed by their holders. The NAS administrator handles reading, correcting, deleting and retaining instance data and logs. Before uninstalling, review the TOS volume removal options and separately handle any retained backups. Use the project issue tracker for packaging issues without private files, credentials or unredacted paths.
