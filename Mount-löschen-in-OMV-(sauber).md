# Mount löschen in OMV (sauber)

## Problem
Du hast einen Mount-Pfad wie z. B.
`/srv/dev-disk-by-uuid-<UUID>`
und willst ihn entfernen.

Wichtig: In OMV darfst du das nicht „nur“ per `umount`/`/etc/fstab` machen, weil OMV Mounts aus der internen Konfig (confdb) verwaltet und bei `omv-salt deploy` wiederherstellt.

## Ziel
Mount **dauerhaft** aus OMV entfernen, ohne dass er wiederkommt.

## Vorgehen

### 1) In OMV-GUI entfernen (empfohlen)
- **Storage → File Systems**: unmounten / entfernen
- **Storage → Shared Folders**: prüfen, ob noch Referenzen existieren

Danach Deploy:
```bash
sudo omv-salt deploy run fstab
```

### 2) Wenn GUI nicht geht: per CLI prüfen & bereinigen

#### a) Mounts/UUID identifizieren
```bash
lsblk -f
mount | grep /srv/dev-disk-by-uuid || true
```

#### b) OMV-Konfig nach UUID durchsuchen
```bash
sudo omv-confdbadm read --prettify | grep -n "<UUID>" || true
```

#### c) Deploy fstab
```bash
sudo omv-salt deploy run fstab
```
Wenn danach keine Treffer mehr kommen, ist der Mount wirklich raus.

## Typische Stolperfallen
- Shared Folder zeigt noch auf den Mount → erst Shared Folder entfernen/ändern.
- Docker/Compose nutzt Pfade auf dem Mount → Container stoppen/umziehen.

---

**Siehe auch:**
- [[OMV Software Failure Fix|OMV-Software-Failure-Fix]]
