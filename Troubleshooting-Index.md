# Troubleshooting-Index

> Sammelseite: typische Probleme + schnelle Diagnose + Links zu Detailseiten.

---

## Netzwerk / Erreichbarkeit

- **Web-UI nicht erreichbar**
  - Prüfen: IP geändert? DHCP-Reservation?
  - Check: `ip a`, `ip r`
  - Link: `OMV-Installation-(Raspberry-Pi-OS-Debian)`

- **DNS-Probleme / Pi-hole wirkt nicht**
  - Check: Client nutzt wirklich Pi-hole als DNS
  - Check: `dig`, `nslookup`

---

## Storage / Mounts

- **Platte wird nicht angezeigt / falsches Filesystem**
  - Check: `lsblk -f`
  - Link: `OMV-Storage-einrichten`

- **SMB Shares nicht erreichbar**
  - Check: Dienst läuft? Firewall?
  - Check: `systemctl status smbd`

---

## Docker

- **Container startet nicht (Ports belegt)**
  - Check: `ss -tulpn | grep -E ':80|:443|:53'`
  - Link: `Docker-auf-OMV-(Best-Practices)`

- **Container kann nicht schreiben (Permissions)**
  - Check: Ordnerrechte auf Host (`ls -la`)
  - Lösung: UID/GID/`PUID`/`PGID` passend setzen
  - Link: `Docker-auf-OMV-(Best-Practices)`

- **Docker-Logs fressen Speicher**
  - Lösung: `daemon.json` log-opts setzen
  - Link: `Docker-auf-OMV-(Best-Practices)`

---

## Updates / Systemzustand

- **System instabil nach Update**
  - Check: `systemctl --failed`
  - Check: `journalctl -p 3 -xb`

---

## ToDo: Projekt-spezifische Troubleshooting-Seiten

Sobald wir die Chat-Export-Infos sauber extrahiert haben, ergänze ich hier direkte Links auf:

- `Projekt-Pi-hole` (inkl. DNS-Fallen, DHCP vs. statisch, Upstream-DNS)
- Reverse Proxy (NPM/Traefik)
- Backup/Restore-Fälle

