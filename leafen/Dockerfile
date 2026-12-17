ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base:3.24
ARG LEAFEN_VERSION=0.10.0

FROM ghcr.io/leafen-org/leafen:${LEAFEN_VERSION} AS leafen

FROM ${BUILD_FROM}

# Leafen selbst holen wir aus dem offiziellen Image: es ist distroless (ohne
# Shell) und traegt das statisch gelinkte Go-Binary mit eingebetteten
# Web-Assets. Nur das Binary holen wir heraus — die HA-Basis bringt s6-overlay,
# bashio und jq mit, die das offizielle Image nicht hat.
#
# Der Stage-Name (statt einer Image-Referenz direkt im COPY) ist noetig:
# BuildKit expandiert keine Variablen in --from.
COPY --from=leafen /usr/local/bin/leafen /usr/local/bin/leafen
COPY --from=leafen /usr/share/licenses/leafen/ /usr/share/licenses/leafen/

# Leafen laeuft als root und uebernimmt die Rechte seiner Datenordner selbst
# (das Image startet bewusst als USER 0:0, damit ein gemounteter Ordner
# unabhaengig von seinem Besitzer beschreibbar ist — auf einem NAS gehoert
# /share nicht root).
#
# LEAFEN_CONTAINER_RUNTIME=1: Leafen nimmt /data als Datenordner, damit jedes
# Kommando im Add-on (backup, setup status, account) denselben Ordner trifft.
# LEAFEN_SETUP_OPEN_MODE=print: die Setup-Adresse wird ins Log geschrieben
# (im Add-on gibt es keinen Bildschirm, auf dem Leafen sie oeffnen koennte).
ENV LEAFEN_CONTAINER_RUNTIME=1 \
    LEAFEN_SETUP_OPEN_MODE=print \
    TMPDIR=/data/.leafen_temp

COPY rootfs /

# s6 startet die Services ueber die run-Skripte — sie muessen ausfuehrbar sein.
RUN chmod a+x /etc/services.d/leafen/run

WORKDIR /
EXPOSE 8090
STOPSIGNAL SIGTERM
# Die HA-Basis hat ENTRYPOINT ["/init"] (s6-overlay) bereits gesetzt — ein
# eigenes CMD ["/init"] wuerde /init /init starten und der Container
# beendet sich sofort ("can only run as pid 1").
