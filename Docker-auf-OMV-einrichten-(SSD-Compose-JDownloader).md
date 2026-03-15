# Docker auf OMV einrichten (SSD, Compose, Services)

## Ziel
Docker auf OMV so einrichten, dass:
- Container/Volumes auf einer SSD liegen (Performance)
- Daten (Downloads/Media) auf HDDs liegen
- Updates/Backups planbar sind

## Best Practices (Kurz)
- Docker-Datenverzeichnis auf SSD (nicht auf SMR-HDD)
- Volumes sauber strukturieren
- PUID/PGID korrekt setzen
- Shared Folders in OMV sauber anlegen und in Compose mounten

## Schnellchecks
```bash
docker info
systemctl status docker --no-pager
```

## Compose
Wenn du das OMV-Compose Plugin nutzt: Stack pro Service, Volumes im Stack-Ordner.

## Wenn Docker nicht startet
Oft ist die Ursache: SSD/Mount fehlt.

Prüfen:
```bash
lsblk -f
mount | grep -E '/srv/dev-disk-by-uuid' || true
journalctl -u docker -n 200 --no-pager
```

---

**Siehe auch:**
- [[Docker auf OMV (Best Practices)|Docker-auf-OMV-(Best-Practices)]]
- [[JDownloader in Docker auf OMV – Download-Ordner-Rechte|JDownloader-in-Docker-auf-OMV---Download-Ordner-Rechte]]
- [[Mount löschen in OMV (sauber)|Mount-löschen-in-OMV-(sauber)]]
