# Persönliche App – Grundregeln für Claude

Verbindliche Architektur: `ARCHITEKTUR.md` (Dokumentversion 3.1) im Claude-Projekt „Persönliche App“ (Variante A: App auf GitHub Pages, Push- und Sync-Dienst als Cloudflare Worker in `worker/`). Der frühere Nachtrag ist dort eingearbeitet. Dieselben Regeln stehen in `PROJEKTANWEISUNGEN.md` im Projekt.

## Arbeitsweise

1. **Veröffentlichen:** Direkt auf `main` pushen. Darf die Sitzung nicht auf `main` pushen, auf einen Branch `claude/<kurzname>` pushen; der Workflow `.github/workflows/deploy.yml` übernimmt ihn in `main` (fast-forward, sonst Merge-Commit), löscht den Branch und veröffentlicht. Kein Pull Request. **Danach den Actions-Lauf prüfen** (Workflow „Veröffentlichen“; bei Worker-Änderungen auch „Workers Builds: pa-push“). Bei einem Merge-Konflikt bricht der Workflow ab und veröffentlicht nichts – dann melden. Meldet `deploy-pages` „Multiple artifacts“, den Lauf neu starten.
2. **Alles mit aktualisieren**, was zur Änderung gehört:
   - `APP_VERSION` (Konstante **und** Meta-Tag `app-version`) erhöhen.
   - **Changelog:** Hauptquelle ist `CHANGELOG.md` – vollständig, mit technischen Details, Liste der geänderten Dateien und Hinweisen zu Daten/Worker. Der interne `CHANGELOG` in `index.html` ist die Kurzfassung für *Einstellungen → Über*: gleiche Version und gleiches Datum, je Änderung eine Zeile, ohne Dateiliste und Deploy-Hinweise. Reihenfolge: zuerst `CHANGELOG.md`, daraus den internen Eintrag ableiten.
   - Bei Änderungen an `sw.js`: `SW_VERSION` erhöhen. Modulversion (`version`) des geänderten Moduls erhöhen.
   - Die neue `index.html` im Claude-Projekt ersetzen (`claude/index.html`), betroffene Projektdokumente nachziehen.
3. Neue Version = vollständige neue `index.html` (nie nur Ausschnitte).
4. Ändert sich der Worker: zuerst Worker deployen, dann Frontend. Worker-API nur abwärtskompatibel. Neue D1-Migration = neue Datei.
5. Kein Datenverlust: Modul-IDs nie ändern, veröffentlichte Migrationen nie ändern, Schema-Version bei Strukturänderungen erhöhen und Migration mitliefern.
6. Keine Geheimnisse und keine persönlichen Daten im Repo.
7. Erinnerungsregel (immer das gewählte Intervall) existiert in `index.html` (Kern: Schedule) und `worker/src/schedule.js` – immer an beiden Stellen ändern und mit `Schedule.selfTest()` bzw. `worker/test/schedule.test.mjs` prüfen.
8. Vor dem Push prüfen: alle `<script>`-Blöcke syntaktisch fehlerfrei (`node --check`), bei Änderungen an Erinnerungen/Sync möglichst im Browser testen.

## Oberfläche

- **Untere Tab-Leiste: nur Symbole, keine Beschriftung.** Der Modulname steht nur als `aria-label`/Tooltip (und in der breiten Seitenleiste ab 900 px). Jedes neue Modul braucht deshalb ein eindeutiges, schlichtes Linien-Symbol (`ctx.ui.icon`), keine Emojis.
- Symbol des Moduls Ernährung: Apfel (`apple`). Taschenrechner: `calculator`. Einkaufen: Einkaufswagen (`cart`).
- Tab-Leiste scrollt waagerecht, wenn nicht alle Symbole passen (kein Scrollbalken); das aktive Symbol wird eingeblendet.
- **Cleanes Layout:** knappe Beschriftungen, Abkürzungen, wo möglich nur Symbole (mit `aria-label`/`title`). Keine Erklär- oder Einrichtungstexte in Modulen und Einstellungen – Erklärungen gehören in **Einstellungen → Dokumentation** (bei neuen Funktionen dort ergänzen). Hinweise nur, wenn sie wirklich nötig sind (z. B. Datenverlust droht), dann einzeilig.
- Einstellungen: Menü mit Unterseiten `#/einstellungen/<bereich>` (sync, benachrichtigungen, darstellung, daten, module, doku, ueber). Neue Einstellungsbereiche einem Menüpunkt zuordnen statt die Seite zu verlängern.
- Startseite: Datum + Kennzahlen (`homeStats`) oben, Hinweise, Widgets (`widget`: ToDo-Fenster, darunter Mini-Übersicht Ernährung), darunter Modul-Schaltflächen nur für Module ohne `homeTile: false` (ausgeblendet: ToDos, Tägliche Ziele, Belohnungen, Ernährung, Einkaufen).

## Punkte

- Punkte nur über `ctx.points.set(bezug, betrag, grund)` buchen – feste Bezüge je Aktion (z. B. Datensatz-ID), Betrag 0 = zurückgenommen, nie löschen. Punktwerte als `points: [{ id, label, default }]` im Modul deklarieren, Standard 0; einstellen über `ctx.points.settingsSection()` im Einstellungsdialog des Moduls.
- Die Modul-ID `belohnungen` ist für das Punktebuch reserviert.

## Erinnerungen (Lehren aus 1.8.2–1.8.4)

- Erinnerungen nie löschen und unter derselben ID neu anlegen, um sie „zurückzusetzen“ – verschieben (`moveTo`, `snoozeUntil`) oder `reopen` verwenden. Der Server führt `last_sent_at` per MAX zusammen; ein Zurücksetzen erzeugt sonst eine Sync-Endlosschleife.
- Je Eintrag nur eine sichtbare Mitteilung (Einmal-Benachrichtigung); Mitteilungen werden geschlossen, sobald die Erinnerung gesehen, erledigt, verschoben oder gelöscht ist.
