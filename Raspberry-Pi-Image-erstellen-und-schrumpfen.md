# Raspberry Pi Image erstellen & schrumpfen (Backup)

Diese Seite beschreibt ein einfaches Script/Runbook, um ein Raspberry‑Pi‑Image zu erstellen, zu schrumpfen und als ZIP abzulegen.

> Hinweis: Die Inhalte stammen aus dem Chat-Export (ID `91a8ca15-aed4-4330-b806-d543133d16fe`). Das Script ist **ein Template** und muss an dein Setup angepasst werden (Mountpoint, Device-Pfade, shrink.sh).

---

## Ziel
- Image-Datei auf eine USB-HDD schreiben
- Root-Partition im Image verkleinern (resize2fs -M)
- Ergebnis zippen

## Voraussetzungen
- Linux-System (z. B. OMV/Debian auf dem Pi)
- Genug freier Speicher auf der Zielplatte
- Tools: `dd`, `losetup`, `e2fsck`, `resize2fs`, `zip`

---

## Script (Template aus dem Export)

```bash
#!/bin/bash

# Variablen
USB_HDD_MOUNT_POINT="/Media/usb_hdd"
IMAGE_NAME="Rpi4_$(date +'%Y%m%d_%H%M%S').img"
SOURCE_IMAGE="${USB_HDD_MOUNT_POINT}/${IMAGE_NAME}"
RESIZED_IMAGE="${USB_HDD_MOUNT_POINT}/resized_${IMAGE_NAME}"
ZIPPED_IMAGE="${USB_HDD_MOUNT_POINT}/final_${IMAGE_NAME}.zip"
SHRINK_SCRIPT="/Pfad/zum/shrink.sh" # Passe den Pfad zum shrink.sh-Skript an

# Überprüfe, ob das Verzeichnis bereits eingehängt ist
if [ ! -d "$USB_HDD_MOUNT_POINT" ]; then
    echo "Verzeichnis $USB_HDD_MOUNT_POINT ist nicht eingehängt. Mounte es jetzt."
    # Füge hier Befehle zum Mounten des Verzeichnisses ein
fi

# Schritt 1: Erstelle das Raspberry Pi-Image
echo "Schritt 1: Erstelle das Raspberry Pi-Image"
dd if=/dev/zero of=$SOURCE_IMAGE bs=1M count=1024
# Hier füge weitere Befehle ein, um das Image zu konfigurieren

# Schritt 2: Schrumpfe das Image
echo "Schritt 2: Schrumpfe das Image"
sudo losetup -f -P $SOURCE_IMAGE
sudo e2fsck -f /dev/loop0p2
sudo resize2fs -M /dev/loop0p2
sudo losetup -d /dev/loop0

# Schritt 3: Kopiere das geschrumpfte Image
echo "Schritt 3: Kopiere das geschrumpfte Image"
cp $SOURCE_IMAGE $RESIZED_IMAGE

# Schritt 4: Zippe das Image
echo "Schritt 4: Zippe das Image"
zip $ZIPPED_IMAGE $RESIZED_IMAGE

# Schritt 5: Führe das shrink.sh-Skript aus
echo "Schritt 5: Führe das shrink.sh-Skript aus"
$SHRINK_SCRIPT $RESIZED_IMAGE

# Aufräumen
echo "Aufräumen"
rm $SOURCE_IMAGE $RESIZED_IMAGE

echo "Prozess abgeschlossen: $ZIPPED_IMAGE erstellt"
```

---

## Wichtige Anpassungen / Stolperfallen

### 1) Das Script erzeugt aktuell **kein echtes SD-Card-Backup**
Im Export steht `dd if=/dev/zero ...` – das erzeugt nur eine Datei voller Nullen und **liest nicht** von der SD-Karte.

Für ein echtes Backup brauchst du typischerweise sowas wie:

```bash
sudo dd if=/dev/mmcblk0 of="$SOURCE_IMAGE" bs=4M status=progress conv=fsync
```

> `if=` muss auf dein SD-Device zeigen (meist `/dev/mmcblk0`).

### 2) Loop-Device nicht hart auf `/dev/loop0` festnageln
Im Template wird `/dev/loop0p2` verwendet. Sicherer ist:
- Loop-Device in eine Variable schreiben (`LOOP=$(losetup -f --show -P ...)`)
- dann `${LOOP}p2` verwenden.

### 3) Reihenfolge „zippen“ vs. `shrink.sh`
Im Template wird erst gezippt und danach `shrink.sh` ausgeführt. Falls `shrink.sh` das Image verändert, solltest du:
- erst shrinken
- dann zippen

### 4) `e2fsck`/`resize2fs` nur für ext-Dateisysteme
Das funktioniert nur, wenn Partition 2 im Image ein ext-Dateisystem ist.

---

## Minimal-Variante (aus dem Export, ohne shrink.sh)

```bash
#!/bin/bash

SOURCE_IMAGE="original_image.img"
RESIZED_IMAGE="resized_image.img"
ZIPPED_IMAGE="final_image.zip"

echo "Schritt 1: Erstelle das Raspberry Pi-Image"
dd if=/dev/zero of=$SOURCE_IMAGE bs=1M count=1024

echo "Schritt 2: Schrumpfe das Image"
sudo losetup -f -P $SOURCE_IMAGE
sudo e2fsck -f /dev/loop0p2
sudo resize2fs -M /dev/loop0p2
sudo losetup -d /dev/loop0

echo "Schritt 3: Kopiere das geschrumpfte Image"
cp $SOURCE_IMAGE $RESIZED_IMAGE

echo "Schritt 4: Zippe das Image"
zip $ZIPPED_IMAGE $RESIZED_IMAGE

echo "Aufräumen"
rm $SOURCE_IMAGE $RESIZED_IMAGE

echo "Prozess abgeschlossen: $ZIPPED_IMAGE erstellt"
```

---

## Nächster Schritt
Wenn du willst, baue ich dir daraus eine **saubere, sichere** Version (mit Auto-Loop-Device, echtem `dd if=/dev/mmcblk0`, Logging, Fehlerbehandlung, optionalem `pigz`), aber dafür brauche ich nur 2 Infos:
- Welches Device ist die SD-Karte bei dir (`lsblk` Screenshot/Output reicht)?
- Wohin soll das Backup (Mountpoint/Pfad)?
