# JDownloader in Docker auf OMV: Download-Ordner-Rechte (PUID/PGID, ACL, SMB)

Ziel: JDownloader (als Docker-Container auf OMV) soll **ohne Permission-Fehler** in einen Download-Ordner schreiben können (z. B. auf einer Datenplatte oder einem SMB/CIFS-Share).

> TL;DR: Vermeide `chmod 777`. Setze stattdessen **korrekte UID/GID (PUID/PGID)** und/oder **ACLs** auf dem Zielordner.

---

## 1) Grundprinzip: Warum gibt es Permission-Probleme?

Docker-Container laufen mit einem Benutzer **innerhalb** des Containers.

- Läuft der Prozess im Container als `root`, kann er zwar oft schreiben, aber du bekommst später Chaos bei Besitzrechten.
- Läuft er als unprivilegierter User, scheitert er, wenn der Host-Ordner nicht passend berechtigt ist.

Viele Images (auch JDownloader) unterstützen dafür:

- `PUID` = User-ID auf dem Host
- `PGID` = Group-ID auf dem Host
- optional `UMASK`/`UMASK_SET`

Damit schreibt der Container mit **denselben IDs**, die auf dem OMV-Host existieren.

---

## 2) Vorbereitung in OMV: Benutzer/Gruppe festlegen

Empfehlung:
- Lege in OMV einen eigenen User an, z. B. `jdownloader`
- Nutze eine Gruppe, die Zugriff auf den Download-Share hat (z. B. `users` oder eine eigene Gruppe `downloaders`)

### UID/GID herausfinden (OMV Host)
Auf dem OMV-Host:

```bash
id jdownloader
```

Beispielausgabe:
- UID = `1002`
- GID = `100`

Diese Werte brauchst du gleich als `PUID`/`PGID`.

---

## 3) Docker Compose: Volume + PUID/PGID korrekt setzen

### Beispiel (Compose)
Passe Pfade und IDs an:

```yaml
services:
  jdownloader:
    image: jlesage/jdownloader-2
    container_name: jdownloader
    environment:
      - PUID=1002
      - PGID=100
      # optional:
      # - UMASK=002
    volumes:
      - /srv/dev-disk-by-uuid-XXXX/downloads:/output
    restart: unless-stopped
```

Wichtig:
- Der Host-Pfad links muss **existieren**.
- Der Container-Pfad rechts ist beim Image typischerweise `/output` (prüfe im Image-Doku/README).

---

## 4) Rechte am Host-Ordner sauber setzen (ohne 777)

### Variante A (einfach): Besitz auf den JDownloader-User setzen

```bash
# Beispielpfad
DOWNLOAD_DIR=/srv/dev-disk-by-uuid-XXXX/downloads

# Besitz setzen
sudo chown -R jdownloader:users "$DOWNLOAD_DIR"

# sinnvolle Rechte (rw für owner+group, kein write für others)
sudo chmod -R 775 "$DOWNLOAD_DIR"
```

Wenn du willst, dass neue Dateien/Ordner automatisch gruppen-schriebbar bleiben:

```bash
sudo chmod g+s "$DOWNLOAD_DIR"
```

### Variante B (OMV-typisch, flexibel): ACLs setzen

Wenn mehrere Nutzer/Services schreiben sollen (z. B. SMB-User + Container), sind ACLs oft die beste Lösung.

Beispiel:

```bash
DOWNLOAD_DIR=/srv/dev-disk-by-uuid-XXXX/downloads

# ACL für User
sudo setfacl -R -m u:jdownloader:rwx "$DOWNLOAD_DIR"

# Default-ACL, damit neue Dateien/Ordner es erben
sudo setfacl -R -d -m u:jdownloader:rwx "$DOWNLOAD_DIR"
```

Kontrolle:

```bash
getfacl "$DOWNLOAD_DIR" | sed -n '1,80p'
```

---

## 5) Häufige Fehlerbilder + Checks

### Fehler: „Permission denied“ im Container-Log
Checks:

1) Ist das Volume korrekt gemountet?
```bash
docker exec -it jdownloader ls -la /output | head
```

2) Mit welcher UID/GID läuft der Prozess?
```bash
docker exec -it jdownloader id
```

3) Wie sehen die Rechte auf dem Host aus?
```bash
ls -ld /srv/dev-disk-by-uuid-XXXX/downloads
ls -la /srv/dev-disk-by-uuid-XXXX/downloads | head
```

### Fehler: Download landet woanders (nicht im Share)
- Prüfe, ob JDownloader wirklich nach `/output` konfiguriert ist.
- Prüfe, ob du in der Compose-Datei wirklich den richtigen Host-Pfad gemountet hast.

---

## 6) Sonderfall: Download-Ziel ist ein SMB/CIFS-Mount

Wenn du ein **CIFS-Mount** als Download-Ziel nutzt, können Linux-Rechte „anders“ wirken.

Wichtige Punkte:
- Setze in der CIFS-Mount-Option ggf. `uid=...`, `gid=...`, `file_mode=...`, `dir_mode=...`
- Alternativ: nicht direkt CIFS mounten lassen, sondern auf ein lokales Dateisystem schreiben und über SMB **freigeben** (oft stabiler).

---

## 7) Empfehlung (Best Practice)

1. **Lokaler Datenträger** (ext4) unter OMV als Shared Folder
2. JDownloader-Container schreibt nach `/output` auf diesen Shared Folder
3. Zugriff für deine Nutzer per SMB über OMV-Freigabe
4. Rechteverwaltung über **ACLs** oder saubere User/Group-Strategie

---

## Troubleshooting-Notiz

Wenn du mir sagst:
- welches JDownloader-Image du nutzt (z. B. `jlesage/jdownloader-2` oder anderes)
- deinen Host-Pfad (z. B. `/srv/dev-disk-by-uuid-.../downloads`)
- und ob SMB im Spiel ist

…kann ich dir die Compose + ACLs exakt passend formulieren.
