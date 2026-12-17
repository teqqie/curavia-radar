# Zu CuraVia Radar beitragen

## Fehlende oder unpassende Treffer melden

Öffne ein [Issue](https://github.com/teqqie/curavia-radar/issues/new) mit dem Link zur öffentlichen Bekanntmachung, dem Datum des Laufs und dem erwarteten Ergebnis. Erkläre kurz, warum das Verfahren in den Feed gehört oder weshalb der Treffer unpassend ist. Bei einer falschen Entfernung helfen die Felder `plz`, `nuts` und `ort_genauigkeit`.

Bitte verwende ausschließlich öffentliche Vergabedaten oder erfundene Beispiele. Lass Namen von Fahrgästen, Gesundheitsdaten, Zugangsdaten und interne Unterlagen weg.

## Änderungen vorschlagen

1. Erstelle einen Branch in deinem Fork und beschränke die Änderung auf ein nachvollziehbares Problem.
2. Prüfe die Syntax mit `python3 -m py_compile relay/radar_feed.py`. Unter Windows kannst du `py -3` anstelle von `python3` verwenden.
3. Teste die Änderung mit einem eigenen Ausgabeordner wie in der [Anleitung](README.md) beschrieben. Bei Filtern helfen zwei Beispiele, von denen eines aufgenommen und das andere ausgeschlossen werden soll.
4. Beschreibe im Pull Request das bisherige Verhalten, das neue Ergebnis und deine Prüfung. Lass lokale Ausgaben und die automatisch erzeugten Dateien in `data/` aus dem Patch heraus.

Hilfreich sind besonders reproduzierbare Beispiele für doppelte Meldungen aus beiden Quellen, geänderte Angebotsfristen und ungenaue Ortsangaben.
