# SSH Login Fehler auf frisch geflashtem Raspberry Pi (Host-Key / Auth)

## Problem
Beim ersten SSH-Login auf einen frisch geflashten Raspberry Pi erscheint eine Meldung wie:

- **Host key hat sich geändert / Zertifikat passt nicht**
- danach schlägt der Login fehl (z. B. „Permission denied“, Passwort wird nicht akzeptiert, o. ä.)

Typisch ist:
- Netzwerk ist ok (Pi ist erreichbar)
- SSH-Dienst läuft
- aber **bekannter Host-Key** oder **Auth-Methode** passt nicht.

## Ursache
1. **Host-Key geändert** (z. B. Pi neu geflasht, neue SD-Karte, neues OS) → dein Client hat noch den alten Fingerprint gespeichert.
2. **Falscher User** (häufigster Anfängerfehler):
   - Raspberry Pi OS: meist `pi`
   - Debian/OMV: häufig ein anderer Benutzer, oder `root` ist deaktiviert
3. **Passwort/SSH-Config**: Passwort-Login evtl. deaktiviert, oder du nutzt einen SSH-Key, der nicht passt.

## Lösung (schnell & sauber)

### 1) Alten Host-Key auf dem Client entfernen
Auf deinem **Client** (PC von dem aus du dich verbindest) den gespeicherten Eintrag löschen.

**Linux/macOS:**
```bash
ssh-keygen -R <IP-ODER-HOSTNAME>
```

**Windows (OpenSSH):**
```powershell
ssh-keygen -R <IP-ODER-HOSTNAME>
```

Danach neu verbinden:
```bash
ssh <user>@<IP>
```
und den neuen Fingerprint bestätigen.

### 2) Richtigen Benutzer prüfen
Wenn du unsicher bist, welche User existieren, lokal am Pi (Monitor/Tastatur) einloggen und prüfen:
```bash
cut -d: -f1 /etc/passwd | sort
```
oder gezielt:
```bash
getent passwd | grep -E '^(pi|admin|root):'
```

### 3) SSH-Status prüfen (auf dem Pi)
```bash
sudo systemctl status ssh
sudo journalctl -u ssh -n 200 --no-pager
```

### 4) Auth-Fehler im Log ansehen
Während du dich verbindest:
```bash
sudo tail -f /var/log/auth.log
```

## Troubleshooting
- **„REMOTE HOST IDENTIFICATION HAS CHANGED“** → fast immer Host-Key-Cache (Schritt 1).
- **„Permission denied (publickey)“** → Passwort-Login aus oder SSH-Key fehlt.
- **„Permission denied, please try again“** → falscher User oder falsches Passwort.

## Fortgeschritten
- Passwort-Login aktivieren (nur wenn nötig; besser SSH-Key):
  - Datei `/etc/ssh/sshd_config` prüfen:
    - `PasswordAuthentication yes`
  - danach:
    ```bash
    sudo systemctl restart ssh
    ```

---

**Siehe auch:**
- [[Linux: Benutzer, sudo & SSH|Linux-Benutzer-sudo-&-SSH]]
