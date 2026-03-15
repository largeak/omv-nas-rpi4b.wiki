# Nachschlagewerk (nützliche Commands & Pfade)

Kurze Referenz für häufige Aufgaben. Fokus: Raspberry Pi OS/Debian + OMV + Docker.

---

## System / OS
### Updates
```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

### Speicherplatz
```bash
df -h
lsblk -f
sudo du -xh / --max-depth=1 | sort -h
```

### Dienste / Logs (systemd)
```bash
systemctl status <dienst>
journalctl -u <dienst> --no-pager -n 200
journalctl -xe --no-pager
```

### Netzwerk
```bash
ip a
ip r
ss -tulpn
ping -c 3 1.1.1.1
ping -c 3 google.com
```

---

## SSH
### SSH Key erzeugen
```bash
ssh-keygen -t ed25519
```

### Key auf Server kopieren
```bash
ssh-copy-id <user>@<ip>
```

### SSH Server Logs
```bash
journalctl -u ssh --no-pager -n 200
```

---

## OMV / Storage
### Blockdevices erkennen
```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
blkid
```

### Kernel-Meldungen (USB/SATA Probleme)
```bash
dmesg -T | tail -n 200
```

---

## Docker
### Status
```bash
docker ps
docker images
```

### Compose
```bash
cd /opt/compose/<stack>
docker compose up -d
docker compose ps
docker compose logs -f
```

### Update eines Stacks
```bash
docker compose pull
docker compose up -d
```

### Aufräumen
```bash
docker system prune
```

### Ports belegt?
```bash
ss -tulpn | grep -E ':(80|443|8080)'
```

---

## Typische Pfade (Daumenregeln)
> Je nach OMV-Setup können Pfade variieren. Wichtig ist: **Daten auf dem Datenlaufwerk**, nicht auf der SD.

- Compose Projekte (empfohlen): `/opt/compose/<stack>/`
- Persistente Daten: auf dem OMV-Datenlaufwerk, z.B. unter `/srv/dev-disk-by-uuid-.../` oder via OMV-Shared-Folder-Pfad
- SSHD Config: `/etc/ssh/sshd_config`
