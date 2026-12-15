# Changelog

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
