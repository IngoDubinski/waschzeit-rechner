# Waschzeit-Rechner

Lokaler Rechner für den Waschmaschinen-Startzeitpunkt.

## Verwendung

1. Fertigstellungszeit einstellen.
2. Programmdauer einstellen (Standard: **3:00 Stunden**).
3. Erinnerungstext kopieren oder eine Kalenderdatei herunterladen.
4. Bei der Kalenderdatei die heruntergeladene `.ics`-Datei öffnen und im Kalender speichern.

Die Berechnung läuft lokal. Für sie ist keine Internetverbindung erforderlich.

## Erinnerungen

- **Erinnerungstext kopieren:** Kopiert die errechnete Fertigstellungszeit samt Hinweis in die Zwischenablage.
- **Kalender-Erinnerung herunterladen:** Erstellt eine lokale `.ics`-Datei mit einem Termin „Waschmaschine fertig“ und einer Erinnerung zum Terminbeginn. Die Datei muss anschließend in einer Kalender-App geöffnet und gespeichert werden.

Die Webseite startet bewusst keine Uhr-App, da die Browserübergabe auf Android-Geräten nicht zuverlässig funktioniert.

## Projektdateien

- `index.html` – Waschzeit-Rechner und Erinnerungsfunktionen
- `pflegesymbole.html` – Übersicht der Textil-Pflegesymbole
- `robots.txt` – Crawler-Regeln
