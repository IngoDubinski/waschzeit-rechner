# Waschzeit-Rechner

Lokaler Rechner für den Waschmaschinen-Startzeitpunkt.

## Verwendung

1. Fertigstellungszeit einstellen.
2. Programmdauer einstellen (Standard: **3:00 Stunden**).
3. **„Wecker für ‚Wäsche fertig‘ stellen“** antippen.
4. Android soll die Uhr-App mit der berechneten Fertigstellungszeit und der Bezeichnung **„Waschmaschine fertig“** öffnen.
5. Den Wecker in der Uhr-App speichern.

Die Berechnung läuft lokal. Für sie ist keine Internetverbindung erforderlich.

## Android-Wecker

Die Webseite übergibt die Weckerdaten über einen Android-Intent mit der Aktion `android.intent.action.SET_ALARM`. Android beziehungsweise die installierte Uhr-App muss diese Aktion unterstützen. Die Webseite kann den Wecker nicht ohne Bestätigung speichern.

Der Intent wird im Chrome-kompatiblen Format `intent://` ausgelöst und adressiert auf Xiaomi-Geräten ausdrücklich das Uhrenpaket `com.android.deskclock`. Zusätzlich wird die Kategorie `BROWSABLE` gesetzt. Chrome muss den Start durch eine direkte Nutzergeste auslösen können. Die Uhr-App zeigt den Wecker zur Bestätigung an; die Webseite speichert ihn nicht selbst.

## Projektdateien

- `index.html` – Waschzeit-Rechner und Android-Weckerübergabe
- `pflegesymbole.html` – Übersicht der Textil-Pflegesymbole
- `robots.txt` – Crawler-Regeln
