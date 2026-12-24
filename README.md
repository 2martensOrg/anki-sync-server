# anki-sync-server

Docker image of the official [Anki sync server](https://docs.ankiweb.net/sync-server.html),
built from Anki's own `docs/syncserver` Dockerfile and entrypoint (unmodified) at the
tag in `ANKI_VERSION`. Published to `ghcr.io/2martensorg/anki-sync-server` (linux/amd64).

- Update: change `ANKI_VERSION` to a new Anki release tag; the workflow rebuilds and pushes.
- Run: see `docker-compose.example.yml`. Users are set via `SYNC_USER1=name:password`
  (`SYNC_USER2`, ... for more). Data lives in the `/anki_data` volume.
- Client: in Anki, Preferences > Syncing > self-hosted sync server: `https://<host>/`.
  AnkiDroid: Settings > Sync > Custom sync server (sync URL `https://<host>/`, media URL `https://<host>/msync/`).
