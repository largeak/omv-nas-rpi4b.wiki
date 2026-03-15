# Projekt-Template

Kopiere dieses Template für neue Projektseiten (z.B. Pi-hole, Reverse Proxy, Monitoring, etc.).

## Ziel
Was soll das Projekt leisten? (1–3 Sätze)

## Voraussetzungen
- Hardware/OS
- Netzwerk/Ports
- Abhängigkeiten (Docker, OMV-Plugin, etc.)

## Überblick (Architektur)
- Welche Container/Services?
- Welche Volumes/Pfade?
- Welche Ports/URLs?

## Schritt-für-Schritt
### 1) Ordnerstruktur
```bash
# Beispiel
mkdir -p /opt/compose/<projekt>
```

### 2) Konfiguration
- `.env` Variablen
- Secrets/Passwörter (wo gespeichert?)

### 3) docker-compose.yml
```yaml
services:
  example:
    image: example:latest
```

### 4) Start
```bash
cd /opt/compose/<projekt>
docker compose up -d
```

### 5) Test
- URL aufrufen
- Logs prüfen

## Betrieb
### Updates
```bash
docker compose pull
docker compose up -d
```

### Backup
- Welche Ordner/Volumes sichern?

## Troubleshooting
- Häufige Fehler + Fix

## Fortgeschritten
- Hardening
- Monitoring
- Reverse Proxy

## Referenz
- Links zur offiziellen Doku
