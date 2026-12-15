# Leafen for Home Assistant

Run [Leafen](https://leafen.org) — an open-source (AGPL-3.0) Notion alternative —
as a Home Assistant add-on.

Leafen is a workspace for pages, databases, wikis and automations. This add-on
packages the official Leafen image for Home Assistant OS and gives the container
access to Home Assistant's API, so agents connected to Leafen can read your
home's state.

## Install

**Settings → Add-ons → Add-on Store → ⋮ → Repositories → Add**, then paste the
repository URL:

```
https://github.com/<your-account>/ha-leafen-addon
```

The add-on **Leafen** then appears in the store. Install it and start it.

Open the **Log** tab — it prints the first-run setup address. Open it in a
browser and enter the name of the first administrator.

Leafen is then reachable at `http://<home-assistant>:8090`.

> The port is published directly, not through Home Assistant's ingress.
> Leafen serves its assets from absolute paths and has no base-path support, so
> it cannot sit behind `/api/hassio_ingress/<token>/`. If you would rather not
> expose port 8090 to your network, remove the `ports` entry from
> `leafen/config.yaml` and put a reverse proxy in front of it.

## What the add-on provides

| | |
|---|---|
| Web interface | `http://<home-assistant>:8090` |
| Data | `/share/leafen` (persistent) |
| Backups | `/share/leafen-backups`, daily, last 7 kept |
| Home Assistant access | `hassio_api` + `homeassistant_api` — the container gets the Supervisor token |
| Memory limit | 2 GB by default, configurable |
| Architectures | `amd64`, `aarch64` |

## How Home Assistant access works

The manifest sets `hassio_api: true` and `homeassistant_api: true`. The
Supervisor then provides the container with `SUPERVISOR_TOKEN` and
`SUPERVISOR_API_URL`, which reach:

- `http://supervisor/` — the Supervisor API (add-ons, store, backups)
- `http://homeassistant:8123/` — the Home Assistant Core API

Leafen itself does not use them; they are there for the agents and automations
you connect to Leafen. A Leafen agent can then read entity states and trigger
services, and Leafen's own backups can include Home Assistant's.

## Requirements

- Home Assistant OS 2024.6 or newer (the `config.yaml` manifest format)
- `amd64` or `aarch64`

## Development

```bash
# Build for the local architecture
docker build -t ha-leafen-addon:local --build-arg BUILD_ARCH=amd64 leafen/

# Run it the way the Supervisor would
docker run --rm -p 8090:8090 -v leafen-data:/data ha-leafen-addon:local
```

The add-on is built from the Home Assistant base image so that s6-overlay,
bashio and the Supervisor API are available. Leafen's own image is distroless
and has no shell; only the statically linked `leafen` binary is copied from it.

## License

The add-on's own files are MIT licensed. **Leafen itself is AGPL-3.0-only**
(<https://github.com/leafen-org/leafen>), and the add-on distributes its
binary — the AGPL applies to the combination you run.
