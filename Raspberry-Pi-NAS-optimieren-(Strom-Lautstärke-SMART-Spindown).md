# Raspberry Pi NAS optimieren (Strom, Lautstärke, SMART, Spindown)

## Ziel
Ein Pi-NAS möglichst leise und stromsparend betreiben, ohne Datenintegrität zu gefährden.

## 1) Spindown (HDD Standby)
- Spindown spart Strom/Lärm, erhöht aber Start/Stop-Zyklen.
- Für NAS-Workloads oft sinnvoll mit **moderaten** Zeiten (z. B. 30–60 min), nicht aggressiv.

## 2) SMART-Checks sinnvoll planen
SMART kann Platten aufwecken.

Empfehlung:
- **12h oder 24h** Intervall ist meist sinnvoller als sehr häufig.
- Längere Tests (long) eher nachts/selten.

## 3) Logs & Monitoring
- I/O-Spitzen identifizieren (Docker, SMB, Scrubs, SMART)
- `dmesg` auf USB-Resets prüfen

## 4) USB-Stabilität
- Dockingstation/enclosure mit eigener Stromversorgung
- Gute Kabel, keine wackligen Adapter

---

**Siehe auch:**
- [[Nachschlagewerk (nützliche Commands & Pfade)|Nachschlagewerk-(nützliche-Commands-&-Pfade)]]
