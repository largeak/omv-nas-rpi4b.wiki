# OMV Installation (Raspberry Pi OS / Debian)

> Ziel: Eine saubere, reproduzierbare Basis-Installation für **OpenMediaVault (OMV)** auf einem Raspberry Pi (oder allgemein Debian).
>
> Diese Seite ist bewusst **einsteigerfreundlich**, enthält aber auch **Fortgeschrittenen-Notizen** und typische Stolperfallen.

---

## TL;DR (Kurzablauf)

1. Raspberry Pi OS Lite (64-bit) / Debian installieren, booten, SSH aktivieren.
2. System aktualisieren (`apt update && apt full-upgrade`).
3. Statische IP (oder DHCP-Reservation) festlegen.
4. OMV installieren (per offiziellem Install-Script).
5. Nach Reboot im Web-UI einloggen, Basis-Setup (User, Updates, Zeit, Benachrichtigungen).
6. **Datenplatten erst danach** einbinden (siehe Seite „OMV Storage einrichten“).

---

## Voraussetzungen

- Raspberry Pi (z. B. RPi 4/5) oder Debian-Host
- Netzwerkzugang (LAN empfohlen)
- SSH-Zugang
- (Optional) USB-SATA / SSD / HDD für Daten

---

## 1) OS installieren (Raspberry Pi OS Lite / Debian)

### Raspberry Pi OS (empfohlen für RPi)
- Nutze „Raspberry Pi Imager“
- Image: **Raspberry Pi OS Lite (64-bit)**
- Imager-Settings:
  - Hostname setzen (z. B. `omv-nas`)
  - SSH aktivieren
  - Benutzer anlegen
  - WLAN nur falls nötig (LAN stabiler)

### Debian (allgemein)
- Debian Stable installieren
- SSH Server mit installieren

---

## 2) Erstes Update + Basispakete

Auf dem Host via SSH:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt autoremove -y
sudo reboot
```

Nach dem Reboot wieder einloggen.

Optional (hilfreiche Tools):

```bash
sudo apt install -y curl wget ca-certificates gnupg lsb-release
```

---

## 3) Netzwerk: IP-Adresse „stabil“ machen

Du hast zwei gängige Wege:

### Option A (empfohlen): DHCP-Reservation im Router
- Router vergibt immer dieselbe IP an die MAC-Adresse
- Weniger Risiko, dass man sich „aussperrt“

### Option B: Statische IP auf dem Host
- Nur wenn du weißt, was du tust
- Achtung: DNS/Gateway korrekt setzen

---

## 4) OMV installieren

OMV wird auf Debian/RPiOS typischerweise über das offizielle Install-Script installiert.

> Hinweis: Das Script verändert Systemkomponenten (z. B. Webserver, Dienste, Repo-Quellen). Das ist normal.

```bash
curl -fsSL https://github.com/OpenMediaVault-Plugin-Developers/installScript/raw/master/install | sudo bash
```

Danach: **Geduld**. Installation kann auf dem Pi eine Weile dauern.

Wenn fertig: Reboot

```bash
sudo reboot
```

---

## 5) Erstlogin im Web-UI

- URL: `http://<IP-des-Pi>/`
- Standard-Login (je nach OMV-Version):
  - User: `admin`
  - Passwort: `openmediavault`

### Direkt nach dem Login erledigen
- Admin-Passwort ändern
- Zeitzone / Locale prüfen
- Updates einspielen (OMV → System → Aktualisierungen)
- E-Mail/Benachrichtigungen (optional, aber sehr hilfreich)

---

## 6) Nächste Schritte

- **Storage einrichten**: siehe `OMV-Storage-einrichten`
- **Docker**: siehe `Docker-auf-OMV-(Best-Practices)`

---

## Typische Stolperfallen (und was hilft)

### Stolperfalle: OMV auf „Desktop“-Raspberry-Pi-OS
- Kann funktionieren, aber unnötige Pakete/Services erhöhen Komplexität.
- Empfehlung: **Lite**.

### Stolperfalle: SD-Karte als Dauer-Storage
- SD-Karten sterben bei vielen Writes.
- Empfehlung:
  - OS auf SSD (wenn möglich)
  - oder mindestens: Logs/Container-Daten nicht auf SD

### Stolperfalle: IP ändert sich
- Dann „verschwindet“ das Web-UI.
- Lösung: DHCP-Reservation oder statische IP.

### Stolperfalle: Ports belegt (80/443)
- Wenn du später Reverse Proxy/Container nutzt.
- Best Practice: Reverse Proxy bewusst planen (z. B. NPM/Traefik) und Port-Konflikte vermeiden.

---

## Fortgeschritten: Checks nach der Installation

```bash
# OMV-Version / Basisinfos
cat /etc/os-release
uname -a

# Dienste grob prüfen
systemctl --failed

# Speicher
lsblk -f

# Netzwerk
ip a
ip r
```
