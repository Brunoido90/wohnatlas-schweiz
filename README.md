# Wohnatlas Schweiz

**[Interaktive Karte öffnen ↗](https://brunoido90.github.io/wohnatlas-schweiz/)**

Wo lohnt sich die Wohnungssuche? Dieses unabhängige Projekt vergleicht den Leerstand in Schweizer Gemeinden und die Nähe zu einem selbst gewählten Ort.

## Glasfaser und ÖV am selben Standort

Klicke auf die Karte oder gib Strasse, Hausnummer und Ort ein und wähle einen Treffer. Die Standortabfrage wird an geo.admin.ch gesendet. Beide Ergebnisse erscheinen gemeinsam am Kartenpunkt. Der Ortsvergleich bleibt auf die gewählte Gemeinde bezogen.

Ab Zoom 13 zeigen die **Flächen** den Anteil der Gebäudeeingänge mit gemeldetem Glasfaserangebot im 250 × 250 m grossen Feld.

| Flächenfarbe | Anteil |
| --- | --- |
| Rotbraun | über 0 bis 10 % |
| Gelb | über 10 bis 50 % |
| Hellgrün | über 50 bis 90 % |
| Dunkelgrün | über 90 bis 100 % |

Ungefärbte Flächen können fehlende Daten bedeuten. Der [Breitbandatlas des BAKOM](https://www.bakom.admin.ch/de/breitbandatlas) fasst FTTB und FTTH zusammen. Anbieter nehmen freiwillig teil. Selbst im dunkelgrünen Bereich muss die Verfügbarkeit für die konkrete Wohnung beim Anbieter geprüft werden. Die ÖV-Güteklasse des ARE beschreibt die Erschliessung am gewählten Punkt. Beide Informationen bleiben ausserhalb des Suchwerts.

## Farblegende für Punkte

| Kartenzeichen | Bedeutung |
| --- | --- |
| 🟢 Dunkelgrüner Punkt mit weissem Rand · #006050 | Einer der zehn höchsten Suchwerte bei deiner Gewichtung |
| 🔴 Rostroter Ring · #B93A21 | Die aktuell ausgewählte Gemeinde. Die Farbe hat keine Warnfunktion. |
| Kein Punkt | Die Gemeinde kann trotzdem über die Suche aufgerufen werden. |

Ein Ring kann einen grünen Punkt umschliessen. Die Trefferliste nennt die Ortsnamen, Werte und Distanzen auch ohne Farbcodierung. Die Farben der swisstopo-Grundkarte haben keinen Einfluss auf den Vergleich.

## In drei Schritten vergleichen

1. Gemeinde oder BFS-Nummer eingeben und **Als Bezugspunkt** wählen, etwa deinen Arbeitsort.
2. **Miete** oder **Kauf** wählen. Die Regler gewichten Leerstandsquote, Objektzahl und Nähe von 0 (ignorieren) bis 5 (sehr wichtig).
3. Einen Treffer öffnen. Für den Kostenvergleich eigene Monatsbeträge für Warmmiete, Steuern, Krankenkasse und Arbeitsweg eintragen. Sie bleiben im Arbeitsspeicher des Tabs und gehen beim Neuladen verloren.

## Wie entsteht der Suchwert?

Jedes Kriterium liefert bis zu 100 Punkte. Die Quote erreicht das Maximum bei 2 %, die Zahl leerer Objekte der gewählten Wohnform bei 50. Nähe zählt bei 0 km voll und nimmt bis 60 km Luftlinie linear auf null ab. Die gewichtete Summe wird durch die Summe der Gewichte geteilt. Fehlende Daten bei aktiven Kriterien schliessen eine Gemeinde vom Vergleich aus.

Diese Schwellen sind redaktionelle Entscheidungen. Absolute Objektzahlen begünstigen grosse Orte. Die Entfernung ist eine Näherung, besonders im Gebirge und nach Gemeindefusionen.

## Quellen und Grenzen

- [BFS · Leerwohnungszählung 2026](https://statistik.admin.ch/de/asset/36836250) · 2’110 Gemeinden am 1. Juni 2026. Die Quote umfasst Miet- und Kaufobjekte. Der Stichtag sagt nichts über heutige Inserate oder Mietpreise aus.
- [Swiss Maps](https://github.com/interactivethings/swiss-maps) · Kartenpunkte aus Gebietsdaten von 2021, bei Fusionen teilweise aus einem früheren Teilort. Basiskarte © swisstopo.
- Das Archiv mit sechs BILANZ-Rangplätzen von 2025, die lokalen Presseberichte und die Ombudsberichte für Zürich, Bern, Winterthur und den Kanton Basel-Stadt bleiben vom Suchwert getrennt.

Der Suchwert beschreibt die Wohnungssuche. Er bewertet weder die gesamte Lebensqualität noch die Integrität einer Verwaltung. Beschwerden sind keine nachgewiesenen Verstösse. Für Sicherheit, medizinische Versorgung, effektive Steuern und Mietkosten fehlt ein flächendeckender Vergleich.
