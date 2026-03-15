# OMV: Storage einrichten (Datenträger, Filesystem, Mount, Shares)

Diese Seite beschreibt den typischen Weg in OMV, um ein Datenlaufwerk sauber einzubinden.

> Ziel: **OS auf SD/SSD**, Daten auf separatem Laufwerk, sauber gemountet und als Share per SMB/NFS verfügbar.

## Voraussetzungen
- OMV installiert und Web-UI erreichbar (`http://<ip>/`)
- Datenlaufwerk (USB-SATA SSD/HDD) angeschlossen

## 1) Datenträger prüfen
In OMV:
- **Storage → Disks**: Laufwerk sichtbar?

Auf Shell (optional):
```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,MODEL
```

## 2) (Optional) Wipe
Wenn das Laufwerk „Altlasten“ hat:
- **Storage → Disks → Wipe** (Quick oder Secure)

## 3) Filesystem anlegen
- **Storage → File Systems → Create**
- Dateisystem wählen (häufig: ext4)

> Fortgeschritten: btrfs nur, wenn du weißt warum (Snapshots/Checksumming) und die Implikationen kennst.

## 4) Mounten
- **Storage → File Systems**
- Neues FS auswählen → **Mount**

## 5) Shared Folder anlegen
- **Storage → Shared Folders → Create**
- Pfad/Name sinnvoll wählen (z.B. `data`, `backup`, `media`)

## 6) SMB Freigaben
- **Services → SMB/CIFS → Settings**: aktivieren
- **Shares**: Shared Folder hinzufügen

## 7) Berechtigungen (wichtig)
OMV verwaltet Rechte über Benutzer/Gruppen/ACL.

Typischer Ansatz:
- eigene Gruppe (z.B. `nasusers`)
- Shared Folder: Gruppe mit RW, andere ggf. RO/none

---

## Troubleshooting
- Laufwerk wird nicht angezeigt: anderes USB-SATA-Adapter, Stromversorgung, `dmesg -T` prüfen
- Mount schlägt fehl: Filesystem checken, Wipe/neu anlegen

## Fortgeschritten
- UUID vs. Device-Namen
- SMART Monitoring aktivieren
- Spin-down/Power-Management (vorsichtig)
