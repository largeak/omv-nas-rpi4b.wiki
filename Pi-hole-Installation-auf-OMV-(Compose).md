# Pi-hole Installation auf OMV (Compose)

> Hinweis: In deinem Setup soll Pi-hole idealerweise **nicht** auf dem OMV-NAS laufen, sondern auf einem separaten System. Diese Seite dokumentiert trotzdem die Installation via OMV-Compose, falls du es testweise so betreiben willst.

## Ziel
Pi-hole als Docker-Container über **OMV Compose** betreiben – ressourcenschonend und sauber konfiguriert.

## Voraussetzungen
- Docker läuft stabil
- Feste IP für den Host (oder DHCP-Reservation)
- Ports 53/80 dürfen nicht von anderen Diensten belegt sein

## Compose (Beispiel)
```yaml
services:
  pihole:
    image: pihole/pihole:latest
    container_name: pihole
    hostname: pihole
    network_mode: bridge
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "80:80/tcp"
    environment:
      TZ: "Europe/Berlin"
      WEBPASSWORD: "<set-a-strong-password>"
    volumes:
      - ./etc-pihole:/etc/pihole
      - ./etc-dnsmasq.d:/etc/dnsmasq.d
    restart: unless-stopped
```

## Post-Setup
- WebUI: `http://<host-ip>/admin`
- Upstream DNS zunächst z. B. auf Unbound/DoT/Provider setzen (siehe nächste Seite)

## Ressourcenschonend
- Pi-hole selbst ist leichtgewichtig; wichtig ist eher:
  - keine unnötigen Query-Logs auf langsamen/SMR-Platten
  - persistente Volumes auf SSD

## Troubleshooting
- Port 53 belegt?
  ```bash
  sudo ss -lntup | grep ':53'
  ```

---

**Siehe auch:**
- [[Pi-hole + Unbound + FRITZ!Box Integration|Pi-hole-Unbound-FRITZBox-Integration]]
