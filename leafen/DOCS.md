# Leafen — Notion, rebuilt as open source

Leafen is a workspace for pages, databases, wikis and automations — an open-source
(AGPL-3.0) alternative to Notion. This add-on runs Leafen as a container next to
Home Assistant.

## What you get

- Leafen at **http://<your-home-assistant>:8090**
- A persistent workspace in `/share/leafen` (visible in the File Editor add-on)
- Daily backups in `/share/leafen-backups`, keeping the last seven
- **Home Assistant access from Leafen**: the container gets the Supervisor token,
  so agents and automations connected to Leafen can read Home Assistant's state

## First run

1. Start the add-on and open the **Log** tab. It prints the first-run setup address:

   ```
   Open the Leafen first-run setup URL in a browser:
   http://<your-home-assistant>:8090/setup
   ```

2. Open that address and enter the name of the first administrator.

3. Leafen is ready. Sign in on any other device with a one-time code:

   ```bash
   # the add-on's terminal, or on the host:
   docker exec -w /data/leafen <container> \
       leafen --dir=/data/leafen account device-code --name "Your Name"
   ```

   The code is valid for ten minutes and works once.

   `--dir=/data/leafen` is required: Leafen's data folder is a subfolder of the
   add-on's data folder, and the command otherwise looks for `/data/leafen/data`.
   The container name carries the Supervisor's prefix (`app_<id>_leafen`) — take it
   from `docker ps`.

## Notes

- **The port is not covered by Home Assistant's ingress.** Leafen serves its assets
  from absolute paths (`/assets/…`) and has no base-path support, so it cannot sit
  behind `/api/hassio_ingress/<token>/`. The add-on therefore publishes port 8090
  directly. If you do not want Leafen reachable from your network, remove the
  `ports` entry from `config.yaml` and use a reverse proxy in front of it instead.
- Leafen's own setup (name, language, first administrator) runs in the browser, not
  in the terminal. `leafen setup start` without `--confirmation` only prints a
  one-time request id and creates nothing.
- The memory limit (3 GB by default) is Leafen's own; it sizes its SQLite cache and
  connection pool. Raise it in the add-on's configuration if you import large
  workspaces. The value needs a unit — `3072m` or `8g`, a bare number is ignored.
- **Leafen's data lives in `/data/leafen`, not in `/data`.** The Supervisor puts its
  own add-on options in `/data/options.json` (readable only by root), and Leafen
  runs as uid 65532 — with the data folder on `/data` itself, the scheduled backup
  fails with `open /data/options.json: permission denied`.
- To take a backup by hand:

  ```bash
  docker exec -w /data/leafen <container> \
      leafen --dir=/data/leafen backup --output /share/leafen-backups/manual.zip
  ```

  The command needs Leafen's data folder **and** a working directory it can write
  to — without them Leafen answers `open options.json: permission denied`.

## Links

- Leafen: <https://leafen.org> — <https://github.com/leafen-org/leafen>
- Self-hosting guide: <https://leafen.org/docs/self-hosting>
- License: AGPL-3.0-only
