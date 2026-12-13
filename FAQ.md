# FAQ und Fehlerhilfe

## Die Reihenfolge meines Druckbogens stimmt nicht

1. Im Import-Editor unter **Reihenfolge** die anderen Vorschläge probieren: **Wie gedruckt**, **Doppelseitig, lange Kante**, **Doppelseitig, kurze Kante**.
2. Passt keiner: **Neu wählen** und die Felder selbst in der richtigen Reihenfolge antippen. Die Leiste **Lesereihenfolge** zeigt das Ergebnis.
3. Bei bestehenden Karten: lange auf die Karte drücken → **Felder neu wählen**.

Hilf mit, den Vorschlag zu verbessern: Lege ein [Issue](https://github.com/teffi71/TaKa/issues) an und beschreibe den Aufbau des Bogens (Raster, welche Abschnitte wo stehen, richtige Reihenfolge). Wer einen Mac hat, kann die Ausgabe von [`dump-cells`](Entwicklung#werkzeug-dump-cells) anhängen. Bitte **keine PDFs aus dem THW-Extranet** hochladen.

## Meine PDFs sind im Nachtmodus zu hell oder unleserlich

Zwischen **Invertiert** und **Gedimmt** wechseln: **Einstellungen → Nachtansicht für PDFs**, oder in der Karte über das Listensymbol oben rechts. „Gedimmt“ passt besser zu Karten mit vielen farbigen Kästen oder weißer Schrift auf Farbe. Zusätzlich hilft es, die Bildschirmhelligkeit des iPhones zu senken.

## Die Suche findet nichts in meinem PDF

Fotos und gescannte PDFs enthalten keinen Text, nur Bildpunkte. Suchen lässt sich nur in PDFs mit echtem Text, z. B. aus Word, LibreOffice oder Pages exportiert.

## Meine eigenen Karten sind weg

Eigene Karten liegen nur im Speicher der App auf dem Gerät. Wird die App gelöscht, sind sie auch weg. Nach dem Wiederherstellen eines iCloud- oder Geräte-Backups sind sie wieder da, wenn das Backup sie enthält. Die Original-PDFs am besten zusätzlich in der Dateien-App aufbewahren.

## Ein Link in einer Karte öffnet nicht

Links führen auf Websites Dritter und brauchen Internet. Sie öffnen sich im Browser. Ist eine Seite dauerhaft nicht erreichbar, bitte als Issue melden.

## Welchen Zonenbuchstaben zeigt die DTG-Uhr?

Den deines Geräts: in Deutschland **A** (MEZ, Winter) oder **B** (MESZ, Sommer). Für UTC das Format **UTC (Zulu)** wählen – Uhr antippen oder in den Einstellungen. Welche Schreibweise im Einsatz gilt, legt die Führung fest.

## Die App ist auf Englisch

Die Oberfläche folgt der Sprache des iPhones (Deutsch oder Englisch). Die mitgelieferten Karten sind immer deutsch.

## Darf ich Taschenkarten meiner Organisation importieren?

Für den eigenen Gebrauch auf dem eigenen Gerät: ja. Weitergeben oder veröffentlichen richtet sich nach den Regeln deiner Organisation. In dieses Projekt gehören nur Inhalte aus öffentlichen Quellen.

## Ich habe die App selbst gebaut, nach 7 Tagen startet sie nicht mehr

Mit einem kostenlosen Apple-Konto („Personal Team“) ist die Installation nur 7 Tage gültig. In Xcode erneut **⌘R** drücken – oder die Version aus dem App Store nehmen.

## Ich habe einen Fehler gefunden

Bitte ein [Issue](https://github.com/teffi71/TaKa/issues) anlegen. Bei Inhalten bitte die Quelle nennen, die den richtigen Stand belegt.
