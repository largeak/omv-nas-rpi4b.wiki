# Linux: Benutzer, sudo & SSH

Diese Seite erklärt die Basics, die du für Administration am Pi/Server brauchst.

## Benutzer & Rechte
- **root**: Superuser (volle Rechte). Auf Debian/RPiOS meist per `sudo` statt direktem Login.
- **normaler User** (z.B. `pi`): arbeitet ohne Admin-Rechte.

### sudo
Mit `sudo` führst du einen Befehl als Admin aus:
```bash
sudo apt update
```

Wenn du eine Root-Shell brauchst:
```bash
sudo -i
```

## SSH – Zugriff per Terminal
Einloggen:
```bash
ssh <user>@<ip>
```

### SSH Keys (empfohlen)
1) Key auf deinem Client erzeugen:
```bash
ssh-keygen -t ed25519
```
2) Public Key auf den Server kopieren:
```bash
ssh-copy-id <user>@<ip>
```

Danach kannst du Passwort-Login (optional) deaktivieren.

## Wichtige Dateien/Orte
- SSH Server Config: `/etc/ssh/sshd_config`
- User Home: `/home/<user>/`
- Logs (systemd):
  ```bash
  journalctl -u ssh --no-pager -n 200
  ```

## Nützliche Befehle
- Wer bin ich / Gruppen:
  ```bash
  whoami
  id
  groups
  ```
- Netzwerk prüfen:
  ```bash
  ip a
  ip r
  ping -c 3 1.1.1.1
  ping -c 3 google.com
  ```

---

## Fortgeschritten
### SSH härten (Kurzliste)
- PasswordAuthentication aus
- PermitRootLogin no
- nur Keys
- Fail2ban (optional)

> Wird später in „Betrieb & Sicherheit“ ausführlich dokumentiert.
