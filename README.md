# CuraVia Radar

A small Python tool for monitoring public passenger transport tenders around Friedrichsdorf, Germany. It combines German and EU procurement notices into a daily JSON feed of new and changed entries. It runs with the Python standard library and GitHub Actions.

**[Aktuelle Treffer](data/delta.json) · [Quellenstatus](data/status.json) · [Letzte 14 gültige Läufe](data/delta_verlauf.json) · [Workflow](.github/workflows/curavia-radar.yml)**

## Was der Radar findet

Welche neuen Fahrdienste werden in der Region ausgeschrieben? Hat sich eine Angebotsfrist geändert? CuraVia Radar durchsucht den [Datenservice Öffentlicher Einkauf](https://oeffentlichevergabe.de/) und [Tenders Electronic Daily (TED)](https://ted.europa.eu/) nach Hinweisen auf Personenbeförderung. Beispiele sind Schülerfahrten, Rollstuhlfahrten, Bedarfsverkehr und Shuttlebusse.

Das [Python-Skript](relay/radar_feed.py) liest deutsche Tagesexporte im OCDS-Format und die TED-Such-API. Es prüft Vergabecodes (CPV), Suchbegriffe und Leistungsorte. Bei fehlenden Fristen versucht es, Angaben aus deutschen eForms-Dokumenten zu ergänzen. Ähnliche Meldungen werden anhand von Titel und gegebenenfalls Auftraggeber zusammengeführt.

Ein [Testlauf über 120 Tage](https://github.com/teqqie/curavia-radar/blob/cb50b67ceaf27dd3c7e6e006fec85f5f3b432b87/data/status.json) erfasste 95.420 deutsche Bekanntmachungen und 85 TED-Suchergebnisse. Nach Filterung und Abgleich enthielt der Lauf sieben neue oder geänderte Einträge.

## Feed lesen

1. Prüfe in [status.json](data/status.json) den Zeitstempel `erstellt`, den `gesamtstatus` und die einzelnen Quellen. Bei `teilweise` können Meldungen fehlen.
2. Lies [delta.json](data/delta.json). Bei `gueltig: false` ist der Lauf fehlgeschlagen. Eine leere Liste `eintraege` kann auch bedeuten, dass zu bekannten Verfahren keine Änderung erkannt wurde.
3. Öffne den jeweiligen `link` zur Originalbekanntmachung. Prüfe dort Leistungsort, Lose, Fristen und Teilnahmebedingungen.

Der Radar sucht hauptsächlich im Umkreis von 50 km Luftlinie um Friedrichsdorf. Hochtaunuskreis und Wetteraukreis erhalten Vorrang. Fehlen genaue Ortsdaten, kann das Skript die Kreismitte oder die Adresse des Auftraggebers verwenden. Das Feld `ort_genauigkeit` zeigt, worauf die Schätzung beruht. Bei einer Kreismitte sind bis zu 60 km möglich. Die Suche kann relevante Verfahren übersehen oder fachfremde Treffer liefern.

## Lokal ausprobieren

Du brauchst Python 3.10 oder neuer und eine Internetverbindung für den Abruf. Es sind keine zusätzlichen Python-Pakete oder API-Schlüssel erforderlich. Starte im Stammverzeichnis des Repositorys mit einem eigenen Ausgabeordner. So bleiben die mitgelieferten Daten unverändert.

**Linux und macOS**

```sh
RADAR_DATA=local-data python3 relay/radar_feed.py
```

**Windows PowerShell**

```powershell
$env:RADAR_DATA = "local-data"
py -3 relay/radar_feed.py
```

Für eine einmalige Rückschau kannst du zusätzlich die Umgebungsvariable `NACHERFASSEN_TAGE` setzen, etwa auf `30`. Entferne sie danach wieder. Behalte den Ausgabeordner für weitere Läufe bei, damit der Radar bereits bekannte Meldungen erkennt.

| Datei | Inhalt |
| --- | --- |
| `status.json` | Zeitstempel, Verfügbarkeit und Treffer je Quelle |
| `delta.json` | Neue oder geänderte Einträge des aktuellen Laufs |
| `delta_verlauf.json` | Bis zu 14 gültige Läufe, neuester zuerst |
| `seen.json` | Vergleichsdaten für die Änderungserkennung, mit einer Aufbewahrung von rund 180 Tagen seit der letzten Sichtung |

## Für andere Regionen anpassen

In [relay/radar_feed.py](relay/radar_feed.py) legt `HOME` den Bezugspunkt fest. Prüfe bei einem Regionswechsel auch `P1_PLZ`, die NUTS-Regionen, den Vorfilter in `in_area()` und die Entfernungsgrenzen in `locate()`. Die deutschen PLZ-Koordinaten stammen aus [plz_geocoord](https://github.com/WZBSocialScienceCenter/plz_geocoord). Für andere Verkehrsarten sind insbesondere `REL_CPV`, `TED_CPV` und die Suchmuster relevant.

Der [GitHub-Actions-Workflow](.github/workflows/curavia-radar.yml) ist täglich für 16:17 Uhr Berliner Zeit geplant. Die tatsächliche Startzeit kann abweichen. Er lässt sich auch manuell über **Actions → CuraVia Radar-Feed → Run workflow** starten und schreibt die Ergebnisse in `data/`. In einem eigenen Fork benötigt er dafür Schreibrechte für Repository-Inhalte.

## Mitmachen und Lizenz

Die [Hinweise für Beiträge](CONTRIBUTING.md) erklären, wie du einen fehlenden Treffer oder eine falsche Zuordnung melden kannst.

Für den eigenen Quellcode, den Workflow und die zugehörige Dokumentation gilt die [MIT-Lizenz](LICENSE). Die Lizenz erstreckt sich nicht auf fremde Bekanntmachungen, Geodaten oder Inhalte Dritter in den erzeugten Dateien. Für deren Weiterverwendung gelten die Bedingungen der jeweiligen Quelle.
