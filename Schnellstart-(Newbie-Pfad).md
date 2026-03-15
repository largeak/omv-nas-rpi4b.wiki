# Schnellstart (Newbie-Pfad)

Ziel: Dich schnell von „ich habe einen Pi“ zu einem **laufenden OMV-NAS** mit solider Basis bringen.

## 0) Voraussetzungen
- Raspberry Pi 4B (empfohlen: 4–8GB RAM)
- Netzteil, Netzwerk (LAN empfohlen)
- microSD (nur fürs OS) + **separates Laufwerk** (USB-SATA/SSD/HDD) für Daten
- Ein zweiter Rechner zum SSH-Zugriff

## 1) Basis: OS installieren & SSH aktivieren
1. Raspberry Pi OS Lite installieren (Imager).
2. SSH aktivieren (Imager-Option oder `ssh`-Datei auf Boot-Partition).
3. Pi booten, IP im Router nachsehen.

> Fortgeschritten: statische DHCP-Lease im Router setzen.

## 2) Einloggen & System updaten
Per SSH einloggen:
```bash
ssh pi@<IP>
```
Update:
```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

## 3) OMV installieren
> Hinweis: OMV installiert sich am saubersten auf einem frischen Debian/RPiOS-System.

Platzhalter (wird noch konkretisiert/validiert in der OMV-Seite):
- OMV Installer Script aus offizieller Doku nutzen
- Danach Web-UI öffnen: `http://<IP>/`

## 4) Storage einrichten (grob)
- Datenlaufwerk anschließen
- In OMV: Datenträger → Wipe (falls nötig) → Filesystem anlegen → Mount
- Shared Folders anlegen
- SMB/NFS aktivieren

## 5) Docker (optional, aber empfohlen)
- Docker installieren
- Compose-Struktur anlegen
- Erste Services: z.B. Pi-hole, Watchtower/Diun, etc.

Siehe: [[Docker Grundlagen|Docker-Grundlagen]]

## 6) Backup von Anfang an
Bevor „viel“ drauf ist: Backup-Strategie festlegen.
Siehe: [[Backup-Strategie|Backup-Strategie]]

---

## Troubleshooting (kurz)
- Kein SSH: prüfen ob SSH aktiviert ist, IP stimmt, Firewall/Router.
- Updates hängen: `df -h` (Platz), DNS prüfen.

## Nächste Seiten (empfohlen)
- [[Linux: Benutzer, sudo & SSH|Linux-Benutzer-sudo-&-SSH]]
- [[Docker Grundlagen|Docker-Grundlagen]]
