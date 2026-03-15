# SMR/CMR Check (FireCuda, HD2510 & Co.)

## Warum ist das wichtig?
SMR-Platten können bei bestimmten Schreiblasten (viele kleine Writes, RAID/Parity, Rebuilds) deutlich langsamer sein.

## FireCuda Gaming 5TB (extern)
Bei externen USB-Gehäusen ist es manchmal schwer sicher zu sagen, welche interne HDD genau verbaut ist.

Praktisch:
- Modell/Seriennummer auslesen (SMART)
- danach Datenblatt checken

## HD2510 (UnionSine/USB-Gehäuse)
"HD2510" ist häufig eher die **Gehäuse-/Produktbezeichnung**, nicht das HDD-Modell.
Daher kann innen alles Mögliche stecken.

## Wie finde ich das echte Modell?
```bash
sudo smartctl -a /dev/sdX | head -n 60
```
Wichtig: `Model Family`, `Device Model`, `Rotation Rate`.

## Empfehlung für NAS-Workloads
- Für „Archiv/Medien“ ist SMR oft ok.
- Für Docker/VMs/Downloads/Entpacken: lieber SSD/CMR.

---

**Siehe auch:**
- [[Raspberry Pi 4B NAS Setup (OMV 8 + USB-SATA)|Raspberry-Pi-4B-NAS-Setup-(OMV-8-USB-SATA)]]
