# Regeln für die wöchentlichen Kalender-Checks

Gilt für alle Sonntags-Aufgaben. Jede Aufgabe pflegt genau eine .ics-Datei in diesem Repository.
Sprache für Meldungen: Deutsch, duzen, kurz.

## Ablauf
1. Repository burlingto47/Kalender klonen (Branch main).
2. Eigene .ics-Datei lesen. Sie ist die einzige Quelle für den Kalenderstand.
3. Per Websuche prüfen: neue, geänderte, abgesagte Termine (laut Aufgabe).
4. Bei Änderungen die komplette Datei neu schreiben, prüfen, committen, pushen.
5. Meldung (siehe unten).

## Inhalt
- Nur offiziell bestätigte Termine (Veranstalter, Verband, Gemeinde, Tourismusamt, Skigebiet), keine Schätzungen.
- Jedes Event behält für immer seine UID, auch wenn sich das Datum ändert. Neue Events bekommen eine neue stabile UID nach dem Schema der Aufgabe.
- Bei Änderung: SEQUENCE +1, DTSTAMP und LAST-MODIFIED aktualisieren.
- Absagen nicht löschen: STATUS:CANCELLED, Titel mit "(abgesagt)", SEQUENCE +1.
- Events, deren Ende mehr als 36 Monate zurückliegt, entfernen. Alles Jüngere bleibt drin.
- Ganztägige Events: DTSTART/DTEND;VALUE=DATE, DTEND exklusiv. Termine mit Uhrzeit mit TZID=Europe/Berlin.
- Immer: TRANSP:TRANSPARENT, LOCATION, kurze DESCRIPTION mit Quelle (URL).
- Ist die Datei noch leer (erster Lauf): Kalender komplett aus offiziellen Quellen aufbauen.

## Dateiformat
- VCALENDAR-Kopf unverändert lassen (X-WR-CALNAME, X-WR-TIMEZONE:Europe/Berlin, REFRESH-INTERVAL, X-PUBLISHED-TTL).
- CRLF-Zeilenenden, Zeilen nach 75 Oktetten falten, Komma/Semikolon/Backslash in Texten escapen.
- Events nach DTSTART sortieren.
- Vor dem Commit prüfen: Datei parst fehlerfrei (z. B. Python-Paket icalendar), keine doppelten UIDs.

## Git
- Nur committen, wenn sich inhaltlich etwas geändert hat. Commit-Nachricht kurz auf Deutsch.
- Vor dem Push git pull --rebase; bei Konflikt einmal neu versuchen.
- Nur die eigene .ics und ggf. die eigene Liste in listen/ ändern, nichts anderes.

## Meldung
- Bei Änderungen: kurze Zusammenfassung als Ergebnis, gegliedert in neu / geändert / abgesagt, je Event eine Zeile mit Datum und Quelle. Patrick muss nichts importieren, das Abo aktualisiert sich selbst.
- Ohne Änderungen: nur "Keine Änderungen" als Ergebnis.
- Falls Projekt-Gedächtnis verfügbar ist: die in der Aufgabe genannte Notiz kurz mit dem Stand aktualisieren.
