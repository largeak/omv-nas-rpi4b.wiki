# Docker auf OMV (Best Practices)

> Ziel: Docker auf OMV so betreiben, dass Updates, Backups, Logs und Storage **vorhersehbar** bleiben.
>
> Fokus: Raspberry Pi / OMV als NAS + Docker-Host.

---

## Grundprinzipien (die fast immer Ärger sparen)

1. **Persistente Daten gehören auf Daten-Storage**, nicht „irgendwo“ im Container.
2. **Ein zentraler Compose-Ordner** (Git-fähig) ist Gold wert.
3. **Volumes/Bind-Mounts konsistent benennen** (Ordnerstruktur!).
4. **Backups sind Dateien**: Compose + `.env` + App-Configs + Daten.
5. **Logs kontrollieren** (sonst SD/SSD voll).

---

## Empfohlenes Ordnerlayout

> Beispiel: Daten liegen unter einem OMV-Shared-Folder (z. B. gemountet nach `/srv/dev-disk-by-uuid-.../`)

### Variante A: „Alles unter /srv/…“ (OMV-typisch)

- Compose-Dateien:
  - `/srv/dev-disk-by-uuid-XXXX/appdata/compose/`
- Persistente App-Daten:
  - `/srv/dev-disk-by-uuid-XXXX/appdata/<stack>/<service>/`
- Gemeinsame Daten (z. B. Medien):
  - `/srv/dev-disk-by-uuid-XXXX/data/...`

Beispiel:

```
/srv/dev-disk-by-uuid-XXXX/
  appdata/
    compose/
      pihole/docker-compose.yml
      proxy/docker-compose.yml
    pihole/
      etc-pihole/
      etc-dnsmasq.d/
    nginx-proxy-manager/
      data/
      letsencrypt/
  data/
    backups/
    media/
```

### Variante B: Convenience-Symlink

Manche legen zusätzlich einen Symlink an:

```bash
sudo ln -s /srv/dev-disk-by-uuid-XXXX/appdata /opt/appdata
```

Dann arbeitet man mit `/opt/appdata/...` (kürzer), aber die echten Daten bleiben sauber auf dem Datenträger.

---

## Docker Compose: Standard-Setup

### Compose pro Projekt/Stack
- Pro Stack ein Ordner mit:
  - `docker-compose.yml`
  - `.env`

Start/Stop:

```bash
cd /srv/dev-disk-by-uuid-XXXX/appdata/compose/pihole
sudo docker compose up -d
sudo docker compose ps
```

### `.env` nutzen
- Ports, Passwörter, Pfade, Domain etc. in `.env` auslagern
- Vorteil: Compose bleibt generisch, Werte sind pro Host anpassbar

---

## Updates (Best Practice)

### Container-Updates
- Variante 1: Manuell pro Stack

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker image prune -f
```

- Variante 2: Watchtower (nur wenn du bewusst Autoupdates willst)
  - Empfehlung: lieber kontrolliert updaten, außer bei „unkritischen“ Services.

### OMV-/System-Updates
- Regelmäßig, aber geplant (Snapshot/Backup vorher)
- Nach Kernel/major Updates: Reboot einplanen

---

## Persistenz richtig machen (Bind-Mounts)

### Regel
- Alles, was du behalten willst (Configs, DBs, Uploads), als Bind-Mount auf Storage.

Beispiel (Pi-hole, nur als Muster):

```yaml
services:
  pihole:
    volumes:
      - ./etc-pihole:/etc/pihole
      - ./etc-dnsmasq.d:/etc/dnsmasq.d
```

---

## Logs begrenzen (wichtig für SD/kleine SSD)

Docker default logging kann wachsen.

### Option: json-file mit Limit
In `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Dann Docker neu starten:

```bash
sudo systemctl restart docker
```

> Achtung: Änderungen am Docker-Daemon beeinflussen alle Container.

---

## Backups (minimal sinnvoll)

Backup-Set pro Stack:
- `docker-compose.yml`
- `.env`
- Persistente Ordner (z. B. `./data`, `./config`, DB)

Beispiel (Archiv):

```bash
cd /srv/dev-disk-by-uuid-XXXX/appdata
tar -czf /srv/dev-disk-by-uuid-XXXX/data/backups/appdata_$(date +%F).tar.gz \
  compose pihole nginx-proxy-manager
```

---

## Troubleshooting (häufige Themen)

### Port-Konflikte
- Symptome: Container startet nicht, „address already in use“
- Check:

```bash
sudo ss -tulpn | grep -E ':80|:443|:53'
```

### Rechte/Permissions auf Bind-Mounts
- Symptome: App kann nicht schreiben
- Check: `ls -la` auf dem Host, UID/GID im Container beachten.

### Storage voll
- Check:

```bash
df -h
sudo docker system df
```

- Aufräumen:

```bash
sudo docker image prune -f
sudo docker container prune -f
```

---

## Verlinkungen

- `OMV-Installation-(Raspberry-Pi-OS-Debian)`
- `OMV-Storage-einrichten`
- `Troubleshooting-Index`
