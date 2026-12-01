# Persönliche App

Modulare, persönliche Web-App. Läuft statisch auf GitHub Pages, Daten liegen im Browser. Optional: eigener Push- und Sync-Dienst (Cloudflare Worker, `worker/`) für Erinnerungen bei geschlossener App und Ende-zu-Ende-verschlüsselten Abgleich zwischen Geräten.

## Veröffentlichen

Automatisch über GitHub Actions (`.github/workflows/deploy.yml`, Pages-Quelle: *GitHub Actions*):

- **Regel:** direkt auf `main` pushen → die App wird veröffentlicht.
- Darf eine Sitzung nicht auf `main` pushen: auf einen Branch `claude/<kurzname>` pushen → der Workflow übernimmt ihn in `main` (fast-forward, sonst Merge-Commit), löscht den Branch und veröffentlicht.
- Danach den Lauf im Tab *Actions* prüfen. Bei einem Merge-Konflikt wird nichts veröffentlicht.
- Jeder Push auf `main` baut auch den Worker (Cloudflare Workers Builds, Root `worker/`).

App: https://mistwe-chefe.github.io/mistwe-mobile/

iPhone: In Safari öffnen → *Teilen → Zum Home-Bildschirm* → App über das Icon starten → Benachrichtigungen erlauben.

## Push & Sync einrichten (einmalig)

Anleitung: [`worker/README.md`](worker/README.md). Danach in der App: *Einstellungen → Push & Sync*.

## Neue Version

Nur `index.html` ersetzen (außer Infrastrukturdateien ändern sich ausdrücklich). Daten bleiben erhalten; vor jedem Versionswechsel legt die App automatisch einen Schnappschuss an.

Architektur: Projektdokument `ARCHITEKTUR.md` (3.0). Arbeitsregeln: `CLAUDE.md`. Changelog: `CHANGELOG.md` (Hauptquelle).
