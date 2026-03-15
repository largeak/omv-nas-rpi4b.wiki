# RSHTECH Dockingstation: UAS & Stabilität

## Fragestellung
Ist die RSHTECH Dockingstation UAS-fähig und taugt sie für ein Raspberry-Pi-NAS?

## Hintergrund
- UAS (USB Attached SCSI) kann Performance verbessern, ist aber auf manchen USB-SATA-Bridges/Kernel-Kombinationen auch eine Quelle für Instabilität.

## Prüfen, ob UAS aktiv ist
Auf dem Pi:
```bash
lsusb -t
```
Wenn du bei dem Gerät `Driver=uas` siehst, ist UAS aktiv.

## Wenn es instabil ist
Symptome:
- USB-Resets in `dmesg`
- Platten verschwinden kurz
- I/O-Errors

Dann:
1. Stromversorgung/Kabel/Port prüfen
2. Testweise UAS deaktivieren (Blacklist/quirks) – nur wenn wirklich nötig

## Labels/Dateisysteme prüfen
Wenn OMV Labels/Dateisysteme nicht sofort anzeigt:
```bash
lsblk -f
sudo blkid /dev/sdX1
```

---

**Siehe auch:**
- [[Raspberry Pi 4B NAS Setup (OMV 8 + USB-SATA)|Raspberry-Pi-4B-NAS-Setup-(OMV-8-USB-SATA)]]
