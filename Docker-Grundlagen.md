# Docker Grundlagen

Docker hilft, Services (z.B. Pi-hole, Home Assistant, *arr, etc.) sauber und reproduzierbar zu betreiben.

## Begriffe
- **Image**: Vorlage (z.B. `nginx:latest`)
- **Container**: laufende Instanz eines Images
- **Volume**: persistente Daten
- **Bind Mount**: Ordner vom Host in den Container einhängen
- **Docker Compose**: Services als YAML definieren und gemeinsam starten

## Installation (Debian/Raspberry Pi OS)
> Wird ggf. noch an OMV-spezifische Empfehlungen angepasst.

Prüfen:
```bash
docker --version
```

## Compose – empfohlene Struktur
Beispiel:
- `/opt/compose/<stack>/docker-compose.yml`
- `/opt/compose/<stack>/.env`
- Persistente Daten nach `/srv/...` oder `/opt/...` (je nach OMV-Layout)

## Minimalbeispiel docker-compose.yml
```yaml
services:
  whoami:
    image: traefik/whoami
    ports:
      - "8080:80"
```

Start/Stop:
```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

## Updates
- Images aktualisieren:
  ```bash
  docker compose pull
  docker compose up -d
  ```
- Aufräumen:
  ```bash
  docker system prune
  ```

---

## Troubleshooting
- Port belegt: `ss -tulpn | grep 8080`
- Container startet nicht: `docker compose logs <service>`

## Fortgeschritten
- Reverse Proxy (Traefik/Nginx Proxy Manager)
- Healthchecks
- Secrets
- Read-only Filesystem / Drop capabilities
