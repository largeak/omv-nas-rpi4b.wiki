# Pi-hole + Unbound + FRITZ!Box Integration (saubere Architektur)

## Zielbild
- Pi-hole als DNS-Filter
- Unbound als lokaler Resolver (rekursiv)
- FRITZ!Box verteilt Pi-hole als DNS an Clients
- OMV-NAS bleibt „Storage/Services“, DNS läuft separat (empfohlen)

## Architektur
```text
Clients -> FRITZ!Box (DHCP) -> Pi-hole -> Unbound -> Root DNS
```

## Voraussetzungen
- Pi-hole Host hat **statische IP** (oder DHCP-Reservation)
- IPv4 und (wenn genutzt) IPv6 berücksichtigen

## Schritte (High-Level)
1. Pi-hole installieren
2. Unbound installieren/als Container betreiben
3. Pi-hole Upstream-DNS auf Unbound setzen (meist `127.0.0.1#5335` oder Container-IP)
4. In der FRITZ!Box DNS-Server auf Pi-hole-IP setzen
5. Testen: `nslookup`, Pi-hole Query Log

## FRITZ!Box Einstellungen (typisch)
- **Heimnetz → Netzwerk → Netzwerkeinstellungen → IPv4-Adressen**
  - Lokaler DNS-Server: Pi-hole IP
- IPv6: je nach Setup ggf. RA/DNSv6 separat (hier sauber planen)

## Tests
Auf einem Client:
```bash
nslookup heise.de
```
Im Pi-hole WebUI:
- Query Log sollte Anfragen zeigen

## Troubleshooting
- Clients nutzen weiterhin 1.1.1.1/8.8.8.8 → DNS in Endgeräten hart gesetzt
- IPv6 umgeht Pi-hole → IPv6-DNS/RA prüfen

---

**Siehe auch:**
- [[FRITZ!Box DNS zurücksetzen|FRITZBox-DNS-zurücksetzen]]
- [[Pi-hole/Unbound Backup auf OMV|Pi-hole-Unbound-Backup-auf-OMV]]
