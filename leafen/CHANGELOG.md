# Changelog









## 1.0.2

- Leafen auf 1.0.2 aktualisiert (automatisch erkannt).
- `LEAFEN_VERSION` in `Dockerfile` und `Dockerfile.aarch64` und die
  Add-on-Version in `config.yaml` folgen der Release-Version.

## 1.0.1

- Leafen auf 1.0.1 aktualisiert (automatisch erkannt).
- `LEAFEN_VERSION` in `Dockerfile` und `Dockerfile.aarch64` und die
  Add-on-Version in `config.yaml` folgen der Release-Version.

## 1.0.0

- Leafen auf 1.0.0 aktualisiert (automatisch erkannt).
- `LEAFEN_VERSION` in `Dockerfile` und `Dockerfile.aarch64` und die
  Add-on-Version in `config.yaml` folgen der Release-Version.

## 0.10.4

- Leafen auf 0.10.4 aktualisiert (automatisch erkannt).
- `LEAFEN_VERSION` in `Dockerfile` und `Dockerfile.aarch64` und die
  Add-on-Version in `config.yaml` folgen der Release-Version.

## 0.10.3

- Leafen auf 0.10.3 aktualisiert (automatisch erkannt).
- `LEAFEN_VERSION` in `Dockerfile` und `Dockerfile.aarch64` und die
  Add-on-Version in `config.yaml` folgen der Release-Version.

## 0.10.2

- Leafen auf 0.10.2 aktualisiert (automatisch erkannt).
- `LEAFEN_VERSION` in `Dockerfile` und `Dockerfile.aarch64` und die
  Add-on-Version in `config.yaml` folgen der Release-Version.

## 0.10.1

- Leafen auf 0.10.1 aktualisiert (automatisch erkannt).
- `LEAFEN_VERSION` in `Dockerfile` und `Dockerfile.aarch64` und die
  Add-on-Version in `config.yaml` folgen der Release-Version.

## 0.10.0

- Leafen auf 0.10.0 aktualisiert (automatisch erkannt).
- `LEAFEN_VERSION` in `Dockerfile` und `Dockerfile.aarch64` und die
  Add-on-Version in `config.yaml` folgen der Release-Version.

## 0.9.1

- First release of the Leafen add-on.
- Runs Leafen 0.9.1 in the Home Assistant base image (s6-overlay, bashio, jq).
- Publishes port 8090 directly — Leafen has no base-path support and cannot be
  served through Home Assistant's ingress.
- Grants the container the Supervisor token (`hassio_api`) and Home Assistant
  API access (`homeassistant_api`), so agents connected to Leafen can read
  Home Assistant's state.
- Persistent data in `/share/leafen`, daily backups in `/share/leafen-backups`
  keeping the last seven.
- Memory limit configurable (default 2 GB).
- Architectures: `amd64`, `aarch64`.
