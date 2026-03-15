# Backup-Strategie

Ziel: Ein NAS ist kein Backup. Diese Seite definiert eine pragmatische Backup-Strategie für OMV + Docker.

## Grundprinzip (3-2-1)
- **3 Kopien** der wichtigen Daten
- auf **2 verschiedenen Medien**
- **1 Kopie extern/offsite**

## Was muss gesichert werden?
### 1) Daten
- Shared Folders (Dokumente, Fotos, etc.)

### 2) Konfiguration
- OMV-Konfiguration (System/OMV)
- Docker Compose Dateien (`docker-compose.yml`, `.env`)
- Container-Daten (Volumes / Bind-Mounts)

### 3) Zugangsdaten/Keys
- SSH Keys, API Tokens (sicher verwahren)

## Backup-Ebenen (empfohlen)
1) **Datei-Backups** der wichtigen Shares (z.B. per `rsync`/restic/borg)
2) **Konfig-Backup** (Compose + relevante Config-Ordner)
3) Optional: **Image/Block-Level** (nur wenn wirklich nötig)

## Minimal-Plan (Start)
- Wöchentlich: Backup der wichtigsten Shares auf USB-Platte
- Täglich: Backup der Compose/Config-Ordner
- Monatlich: Offsite-Kopie (zweite Platte bei Familie/Freund oder Cloud)

## Restore testen
Mindestens 1x pro Quartal:
- Stichprobe: einzelne Datei wiederherstellen
- Docker Stack aus Backup neu deployen

---

## Fortgeschritten
- Immutable Backups (z.B. restic + append-only Repo)
- Snapshot-basierte Backups (btrfs/zfs)
- Monitoring/Reporting (Backup-Job muss „grün“ melden)
