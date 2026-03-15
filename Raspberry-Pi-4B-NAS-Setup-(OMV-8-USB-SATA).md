# Raspberry Pi 4B NAS Setup (OMV 8 + USB-SATA)

## Ziel
OMV 8 auf Raspberry Pi 4B als NAS betreiben, mit mehreren SATA-Festplatten via USB (direkt + Dockingstation).

## Grundprinzipien (wichtig bei USB am Pi)
- USB am Pi ist empfindlicher als „echtes SATA“ (Strom/Reset/UAS)
- **Stromversorgung** ist oft die Hauptursache für Instabilität
- Besser: 
  - SSD für OS/Docker/Services
  - HDDs für Daten/Archiv

## Empfohlene Hardware-Topologie
- Pi 4B Netzteil ausreichend dimensioniert
- Für mehrere 3.5" HDDs: Dockingstation/Enclosure **mit eigenem Netzteil**
- Keine „Bus-powered“ 2.5" Platten in Kaskade ohne Hub

## Setup-Plan
1. OMV installieren (siehe Installationsseite)
2. Storage initialisieren (EXT4, Label, Mount via OMV)
3. Shared Folders anlegen
4. SMB/NFS konfigurieren
5. Docker/Compose auf SSD (Best Practices)

## Checks
- UAS/USB-Geräte prüfen:
  ```bash
  lsusb -t
  ```
- Kernel-Logs bei Aussetzern:
  ```bash
  dmesg -T | tail -n 200
  ```

---

**Siehe auch:**
- [[OMV Installation (Raspberry Pi OS / Debian)|OMV-Installation-(Raspberry-Pi-OS-Debian)]]
- [[OMV: Storage einrichten|OMV-Storage-einrichten]]
- [[Docker auf OMV (Best Practices)|Docker-auf-OMV-(Best-Practices)]]
- [[RSHTECH Dockingstation: UAS & Stabilität|RSHTECH-Dockingstation-UAS-und-Stabilität]]
