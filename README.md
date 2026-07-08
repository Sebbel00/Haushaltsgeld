# Haushaltsgeld – Setup-Anleitung

Eine Seite, drei Bereiche: **Eintragen** (auch per NFC-Tag), **Übersicht** (Tabelle + Summen, alles editierbar) und **Kategorien** (frei anlegen, auch laufende/wiederkehrende Kosten mit eigenem Rhythmus).

## 1. Firebase-Projekt anlegen (5 Minuten)

1. Gehe zu https://console.firebase.google.com und melde dich mit deinem Google-Account an.
2. „Projekt hinzufügen" → Namen vergeben (z. B. `haushaltsgeld`) → Google Analytics kannst du deaktivieren, wird nicht gebraucht.
3. Im Projekt links im Menü: **Build → Realtime Database** → „Datenbank erstellen".
4. Region wählen (z. B. `europe-west1`).
5. Sicherheitsregeln: wähle zunächst **Testmodus**. Das bedeutet: jeder mit der URL kann lesen/schreiben. Für eine private WG-App mit zwei Personen ist das in der Praxis okay, aber die URL sollte nicht öffentlich geteilt werden. Optional kannst du die Regeln später verschärfen (z. B. mit einem einfachen Secret-Query-Parameter) — sag Bescheid, wenn du das willst.
6. Zurück zur Projektübersicht → Zahnrad → **Projekteinstellungen** → runterscrollen zu „Meine Apps" → **Web-App hinzufügen** (</> Symbol) → Namen vergeben → „App registrieren".
7. Du bekommst ein Code-Snippet mit einem `firebaseConfig`-Objekt. Genau diese Werte brauchst du gleich.

## 2. Config in die Datei eintragen

Öffne `index.html`, suche ganz unten im `<script>`-Bereich nach:

```js
const firebaseConfig = {
  apiKey: "DEIN_API_KEY",
  ...
};
```

Ersetze die Platzhalter 1:1 durch die Werte aus deinem Firebase-Snippet (inkl. `databaseURL` — die wird bei der Realtime-Database-Erstellung angezeigt, falls sie im Web-App-Snippet fehlt, findest du sie auch oben in der Realtime-Database-Ansicht in der Konsole).

## 3. Auf GitHub Pages veröffentlichen

1. Neues Repository anlegen, z. B. `haushaltsgeld`.
2. `index.html` (mit ausgefüllter Config) hochladen.
3. Repo → **Settings → Pages** → Branch `main`, Ordner `/ (root)` → Speichern.
4. Für die eigene Subdomain `haushaltsgeld.3dprintsebbel.de`:
   - Im Repo-Root eine Datei **`CNAME`** (ohne Endung) anlegen mit genau einer Zeile Inhalt: `haushaltsgeld.3dprintsebbel.de`
   - Bei deinem Domain-Provider (dort wo `3dprintsebbel.de` verwaltet wird) einen **CNAME-Eintrag** anlegen: Name `haushaltsgeld`, Ziel `DEINUSERNAME.github.io`
   - In den Pages-Settings unter „Custom domain" die Subdomain eintragen und „Enforce HTTPS" aktivieren (kann ein paar Minuten bis Stunden dauern, bis das Zertifikat da ist).

## 4. Kategorien anlegen

Öffne die Seite → Tab **Kategorien** → „+ Neue Kategorie":

- **Einmalig/manuell** (z. B. Essen, Naschen, Haustier, Juicebox): Häkchen bei „Laufende Kosten" weglassen.
- **Laufende Kosten** (z. B. Telefon, Strom, Wasser): Häkchen setzen, Standardbetrag eintragen, dann:
  - **Feste Tag(e) im Monat** – z. B. Miete am 1., Strom am 15. (mehrere Tage möglich)
  - **Alle X Tage** – für alles, was nicht monatlich abgebucht wird (z. B. alle 90 Tage), mit Startdatum

Beim Öffnen der Seite prüft sie automatisch, ob eine laufende Kostenart „fällig" ist, und legt den Eintrag selbstständig an (mit Standardbetrag, aber danach jederzeit editierbar). Es passiert also nichts, solange niemand die Seite öffnet — sie holt beim nächsten Öffnen einfach alle fälligen Termine bis heute nach.

## 5. NFC-Tags beschreiben

Im Tab **Kategorien** siehst du unten die fertige URL pro Kategorie, z. B.:

```
https://haushaltsgeld.3dprintsebbel.de/?kat=juicebox
```

So beschreibst du einen Tag:

1. App **„NFC Tools"** installieren (Android & iOS, kostenlos).
2. Tab „Schreiben" → „URL/URI hinzufügen" → die kopierte Adresse einfügen.
3. Auf den leeren NFC-Tag schreiben (an die Juicebox, den Stromkasten etc. kleben).

Scannt ihr den Tag mit dem Handy, öffnet sich automatisch die Seite mit vorausgewählter Kategorie — ihr müsst nur noch Betrag, Datum (Standard: heute) und wer bezahlt hat eintragen.

## 6. Übersicht

Im Tab **Übersicht**: Filter nach Monat/Kategorie, Summen pro Kategorie und pro Person, jeder Eintrag ist über das Stift-Symbol editierbar oder löschbar (auch automatisch erzeugte Fixkosten-Einträge, falls der Betrag mal abweicht).

---

**Datenschutz-Hinweis:** Da GitHub Pages nur statische Dateien ausliefert, läuft die Speicherung komplett über Firebase im Browser. Es gibt keinen Login — wer die Seiten-URL kennt, kann Daten sehen und ändern. Für eine private WG-Ausgabenliste zu zweit ist das ein akzeptabler Kompromiss, aber gib die URL nicht öffentlich weiter.
