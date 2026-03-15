# OMV „Software Failure“ Fix (Nginx / PHP-FPM / Deploy)

## Problem
OMV zeigt im Web:
- **Software Failure**
- **The server is unavailable to handle this request right now**
- Login-Loop

SSH funktioniert meist noch.

## Ziel
WebGUI wieder stabil ans Laufen bekommen.

## Schritt-für-Schritt

### 1) Basis prüfen
```bash
df -h
sudo systemctl --failed
```
Wenn `/` voll ist: erst Platz schaffen.

### 2) Nginx & PHP-FPM prüfen
```bash
sudo systemctl status nginx --no-pager
systemctl list-units | grep -E 'php.*fpm'
sudo systemctl status php*-fpm --no-pager
```

### 3) Dienste neu starten
```bash
sudo systemctl restart php*-fpm
sudo systemctl restart nginx
```

### 4) Logs lesen
```bash
sudo journalctl -u nginx -n 200 --no-pager
sudo journalctl -u php*-fpm -n 200 --no-pager
```

### 5) OMV-Konfig neu ausrollen
```bash
sudo omv-salt deploy run nginx
sudo omv-salt deploy run php
```

Wenn das nicht reicht:
```bash
sudo omv-salt deploy run all
```

## Häufige Ursachen
- **PHP-FPM abgestürzt** (RAM/I/O/Update)
- **Defekte Mounts** in OMV-Konfig (führen zu Deploy/Service-Problemen)
- **Docker-SSD nicht gemountet** → Root läuft voll / Dienste crashen

## Fortgeschritten
- Health-Check per curl lokal:
  ```bash
  curl -I http://127.0.0.1
  ```
- Konfigtest:
  ```bash
  sudo nginx -t
  ```

---

**Siehe auch:**
- [[OMV Webinterface nicht erreichbar (Nginx/PHP-FPM)|OMV-Webinterface-nicht-erreichbar-(Nginx-PHP-FPM)]]
- [[Mount löschen in OMV (sauber)|Mount-löschen-in-OMV-(sauber)]]
