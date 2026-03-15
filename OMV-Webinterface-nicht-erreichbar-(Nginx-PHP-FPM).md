# OMV Webinterface nicht erreichbar (Software Failure / Login-Loop)

## Symptome
- WebGUI lädt nicht oder bleibt hängen
- Meldung: **"Software Failure"** / **"The server is unavailable to handle this request right now"**
- nach Login direkt wieder Logout / Login-Loop
- SSH-Zugang funktioniert weiterhin

## Häufige Ursachen
- `nginx` läuft nicht oder hängt
- `php-fpm` (PHP FastCGI) ist down / hängt
- Volle Platte (besonders Docker-SSD) oder kaputte Mounts
- Nach Updates inkonsistente Dienste

## Checkliste (schnell)
Auf dem OMV per SSH:

### 1) Grundzustand
```bash
uptime
df -h
free -h
```
Achte besonders auf `/` und Docker-Volumes (z. B. SSD-Mount).

### 2) Dienste prüfen
```bash
sudo systemctl status nginx --no-pager
sudo systemctl status php*-fpm --no-pager
```

### 3) Logs prüfen
```bash
sudo journalctl -u nginx -n 200 --no-pager
sudo journalctl -u php*-fpm -n 200 --no-pager
```

### 4) Neustart (oft ausreichend)
```bash
sudo systemctl restart php*-fpm
sudo systemctl restart nginx
```

Wenn du nicht sicher bist, welche php-fpm Unit heißt:
```bash
systemctl list-units | grep -E 'php.*fpm'
```

## OMV-Deploy (Konfig neu ausrollen)
Wenn WebGUI kaputt ist, hilft oft ein Deploy per CLI:
```bash
sudo omv-salt deploy run nginx
sudo omv-salt deploy run php
```

## Wenn Docker/Mounts die Ursache sind
Wenn Docker auf einer SSD liegt und diese nicht gemountet ist, kann das WebGUI indirekt leiden (I/O, volle Root-Partition, etc.).

Prüfen:
```bash
lsblk -f
mount | grep -E '/srv/dev-disk-by-uuid'
```

## Troubleshooting
- **Platte voll** → erst Platz schaffen (Logs, alte Container/Images, Downloads)
- **Mount kaputt** → toten Mount sauber aus OMV entfernen (siehe Mount-Seite)
- **Nach Update** → `omv-upgrade` + Deploy

---

**Siehe auch:**
- [[OMV Software Failure Fix|OMV-Software-Failure-Fix]]
- [[Mount löschen in OMV (sauber)|Mount-löschen-in-OMV-(sauber)]]
