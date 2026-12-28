# Waschzeit-Rechner

Kleiner, lokal im Browser laufender Rechner für den Waschmaschinen-Startzeitpunkt.

## Verwendung

1. Uhrzeit einstellen, zu der die Wäsche fertig sein soll.
2. Programmdauer auswählen.
3. Auf **„Wecker für ‚Wäsche fertig‘ stellen“** tippen.
4. Auf Android öffnet sich die Uhr-App mit der berechneten Fertigstellungszeit und der Bezeichnung **„Waschmaschine fertig“**.
5. Den vorgeschlagenen Wecker in der Uhr-App speichern.

Die Webapp berechnet alles lokal. Für die Berechnung und das Anlegen des Weckers wird keine Internetverbindung benötigt, sobald die Seite geladen ist.

## Hinweise zu Android

Die Weckerübergabe verwendet die Android-Aktion `android.intent.action.SET_ALARM`. Die Uhr-App muss diese Aktion unterstützen. Android zeigt die Wecker-Erstellung zur Bestätigung an; die Webseite kann den Wecker nicht unbemerkt oder ohne Zustimmung speichern.

Je nach Browser und Hersteller-Uhr-App kann das Öffnen unterschiedlich ausfallen. Falls die Uhr-App nicht automatisch startet, kann die angezeigte Fertigstellungszeit manuell als Wecker eingetragen werden.

## Projektstruktur

- `index.html` – Waschzeit-Rechner
- `pflegesymbole.html` – Übersicht der Textil-Pflegesymbole
- `robots.txt` – Crawler-Regeln
