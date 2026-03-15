# Wiki-Workflow (ChatGPT-Export → GitHub Wiki)

Diese Seite dokumentiert **wie** dieses Wiki entsteht: aus Chat-Exports (ChatGPT), kuratiert und dann als GitHub Wiki versioniert.

Ziel:
- Inhalte gehen nicht verloren
- Änderungen sind nachvollziehbar (Git-Historie)
- „Was hat funktioniert / was nicht“ bleibt dokumentiert

---

## Setup: Arbeitskopie vs. Bare Repo
In diesem Projekt gibt es zwei Orte:

- **Arbeitskopie (Working Tree)** – hier werden Seiten bearbeitet:
  - `/home/largeak/.picoclaw/workspace/repos/omv-nas-rpi4b.wiki`
- **Bare Repo** – dient als Push-Ziel ("origin"):
  - `/home/largeak/git/omv-nas-rpi4b.wiki`

### Warum zwei Repos?
- Die Arbeitskopie ist bequem zum Bearbeiten und Review.
- Das bare Repo ist ein lokales Remote und wird dann (oder ist bereits) mit GitHub synchron.

### Remote prüfen
```bash
git remote -v
```

---

## Tooling / Safety-Guards (wichtig)
Der Assistent (PicoClaw) arbeitet in einer Sandbox und kann **nur innerhalb** von:

- `/home/largeak/.picoclaw/workspace`

arbeiten.

Konsequenzen:
- Bearbeiten/Committen in der Arbeitskopie im Workspace ist möglich.
- Direkter Zugriff auf Pfade außerhalb (z.B. `/home/largeak/git/...`) kann blockiert werden.

**Workaround/Best Practice**
- Repo/Arbeitskopie immer im Workspace halten.
- Push/Sync kann ggf. manuell erfolgen, falls ein Guard `git push` blockt.

---

## Aus Chat-Export zu Wiki-Seiten (Vorgehen)
1. Chat-Logs/Exports sammeln (ZIP/JSON/Markdown)
2. Inhalte in Themen clustern:
   - Setup (Pi/OS/OMV)
   - Storage
   - Docker
   - Netzwerk
   - Backups
   - Troubleshooting
3. Pro Thema eine Seite:
   - Schritt-für-Schritt
   - Erklärungen (Warum)
   - Befehle (copy/paste)
   - "Was ging schief" + Fix
4. Navigation pflegen:
   - `Home.md` als Einstieg
   - `Start-&-Orientierung.md` als Inhaltsverzeichnis
   - `Glossar.md` als Begriffssammlung

---

## Commit-Konvention
- Kleine, thematisch saubere Commits
- Commit-Message: „Add …“, „Fix …“, „Refactor …“

Beispiel:
```bash
git status
# Änderungen prüfen

git add -A

git commit -m "Add <thema> page"

git push
```

---

## Lessons Learned (bisher)
- Wiki-Seiten früh anlegen (Home/Schnellstart/Grundlagen) → senkt Einstiegshürde.
- Troubleshooting direkt dokumentieren, solange es frisch ist.
- Ein Projekt-Template spart später Zeit und sorgt für Konsistenz.
