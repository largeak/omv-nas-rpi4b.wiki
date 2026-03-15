# Pi-hole + Unbound Backup automatisch auf OMV sichern

## Ziel
Pi-hole/Unbound-Konfiguration regelmäßig sichern und auf dem OMV-NAS ablegen.

## Strategie
- Backup wird auf dem Pi-hole-Host erstellt
- Upload/Copy auf OMV via SSH/SCP oder rsync
- Zeitsteuerung via cron/systemd timer

## Was sichern?
- Pi-hole:
  - `/etc/pihole/`
  - `/etc/dnsmasq.d/`
- Unbound:
  - `/etc/unbound/` (oder Container-Volume)

## Beispiel: Backup-Skript
```bash
#!/usr/bin/env bash
set -euo pipefail

TS=$(date +%F_%H%M)
OUT=/tmp/pihole-backup-$TS.tar.gz

tar -czf "$OUT" \
  /etc/pihole \
  /etc/dnsmasq.d \
  /etc/unbound || true

echo "Created: $OUT"
```

## Kopieren auf OMV (Beispiel)
```bash
scp "$OUT" largeak@<omv-ip>:/srv/dev-disk-by-uuid-.../backups/pihole/
```

Oder rsync:
```bash
rsync -av "$OUT" largeak@<omv-ip>:/srv/dev-disk-by-uuid-.../backups/pihole/
```

## Automatisierung (cron)
```bash
crontab -e
```
Beispiel täglich 03:30:
```cron
30 3 * * * /usr/local/sbin/pihole-backup.sh
```

## Fortgeschritten
- SSH-Key ohne Passwort für den Backup-User
- Auf OMV Zielordner mit passenden Rechten/ACLs
- Rotation (z. B. nur letzte 14 Backups behalten)

---

**Siehe auch:**
- [[Backup-Strategie]]
- [[Pi-hole + Unbound + FRITZ!Box Integration|Pi-hole-Unbound-FRITZBox-Integration]]
