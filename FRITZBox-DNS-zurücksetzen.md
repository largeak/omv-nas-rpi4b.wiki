# FRITZ!Box DNS zurücksetzen (auf Standard)

## Wann braucht man das?
Wenn man mit Pi-hole/Unbound/anderen Resolvern experimentiert hat und wieder zurück auf „Standard“ möchte.

## Ziel
FRITZ!Box soll wieder die üblichen DNS-Server nutzen (Provider/automatisch) und keine lokalen Resolver mehr verteilen.

## Schritte
1. FRITZ!Box WebUI öffnen.
2. Zu den DNS-Einstellungen (je nach Modell/Firmware leicht unterschiedlich):
   - **Heimnetz → Netzwerk → Netzwerkeinstellungen**
   - Bereich **IP-Adressen / DNS-Server**
3. Dort:
   - „Lokaler DNS-Server“ entfernen/deaktivieren
   - wieder auf „automatisch“ / Provider-DNS zurück
4. Speichern.

## Danach
- Clients ggf. DHCP-Lease erneuern:
  - Windows: `ipconfig /renew`
  - Linux: NetworkManager reconnect oder `dhclient -r && dhclient`

## Tests
```bash
nslookup example.com
```
und prüfen, ob als DNS wieder die FRITZ!Box/Provider erscheint.

---

**Siehe auch:**
- [[Pi-hole + Unbound + FRITZ!Box Integration|Pi-hole-Unbound-FRITZBox-Integration]]
