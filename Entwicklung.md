# Entwicklung

TaKa ist eine native SwiftUI-App ohne Fremdbibliotheken. Sie braucht kein Netzwerk und speichert nichts außerhalb des Geräts.

## Voraussetzungen

- Mac mit **Xcode 16** oder neuer (getestet mit Xcode 27)
- **XcodeGen**: `brew install xcodegen`
- Zielsystem: **iOS 17** oder neuer, iPhone und iPad

```bash
git clone https://github.com/teffi71/TaKa.git
cd TaKa
xcodegen generate
open TaKa.xcodeproj
```

Das Xcode-Projekt und die `Info.plist` werden aus `project.yml` erzeugt und **nicht eingecheckt**. Nach jeder Änderung an `project.yml` (Version, Team, Einstellungen): `xcodegen generate`.

## Aufbau

```
project.yml               XcodeGen: Targets, Version, Team, Info.plist-Werte
App/TaKa/                 SwiftUI-App
App/Resources/            Übersetzungen, Assets, Datenschutz-Manifest
Packages/TaKaCore/        Logik ohne UI, auch unter Linux testbar
Cards/                    mitgelieferte Karten (Markdown) und Bilder
docs/                     GitHub Pages: Startseite, Datenschutz
Tools/                    Hilfswerkzeuge für den Mac
.github/workflows/ci.yml  CI
```

### TaKaCore

Reines Swift mit Foundation, damit es auf macOS und Linux getestet werden kann:

| Datei | Inhalt |
|---|---|
| `Card.swift` | Kartenmodell: Karte, Seite, Blöcke (Überschrift, Absatz, Liste, Tabelle, Hinweis, Bilder) |
| `CardParser.swift` | liest die Markdown-Karten, erzeugt den durchsuchbaren Klartext |
| `CardSearch.swift` | Volltextsuche, ignoriert Groß-/Kleinschreibung und Akzente |
| `DTG.swift` | DTG formatieren und lesen, Zonenbuchstaben |
| `Speller.swift` | Buchstabiertafeln BOS und ICAO |
| `SheetOrder.swift` | Reihenfolge-Vorschlag für Druckbögen: Doppelte erkennen, Abschnittsnummern, Vorder-/Rückseite |

### App

| Datei | Inhalt |
|---|---|
| `TaKaApp.swift` | App-Start, Einstellungsschlüssel |
| `ContentView.swift` | Kartenliste, DTG-Uhr, Suche |
| `CardReaderView.swift`, `PageContentView.swift` | Kartenansicht, Darstellung der Blöcke, Links, Bilder |
| `PDFPagerView.swift` | eigene PDFs mit PDFKit |
| `CardLibrary.swift` | mitgelieferte und eigene Karten, Import, Umbenennen, Löschen |
| `ImportEditorView.swift`, `PDFCropper.swift` | Import-Editor: Raster, Felder, Zuschneiden, Text in Lesereihenfolge |
| `Appearance.swift` | Farben, Hell/Dunkel/Nacht |
| `ToolViews.swift` | Buchstabier-Helfer, DTG-Rechner, Einführung |
| `SettingsView.swift`, `Favorites.swift`, `KeyboardDismissal.swift` | Einstellungen, Favoriten, Tastatur |

## Tests

```bash
swift test --package-path Packages/TaKaCore
```

Die Tests decken Parser, DTG, Suche, Buchstabieren und den Reihenfolge-Vorschlag ab und prüfen alle Karten in `Cards/` (siehe [Karten schreiben](Karten-schreiben#prüfen)).

## CI

Bei jedem Push auf `main` und jedem Pull Request laufen zwei Jobs:

1. **Core tests (Linux)** – `swift test` im Container `swift:6.0`
2. **App build (iOS Simulator)** – auf macOS: XcodeGen, Tests, App-Build ohne Signatur

Ein Pull Request sollte erst gemergt werden, wenn beide grün sind.

## Übersetzungen

- Die Schlüssel in `Localizable.xcstrings` sind **englisch**, die deutsche Übersetzung steht daneben. Neue Texte in Swift auf Englisch schreiben und die deutsche Fassung im String-Katalog ergänzen.
- Xcode schreibt den Katalog beim Bauen manchmal neu (Sortierung, „stale“-Markierungen). Diese Änderung einfach mit einchecken, z. B. `Xcode: string catalog format`.

## Werkzeug: dump-cells

Zeigt auf dem Mac, wie TaKa einen Druckbogen liest – nützlich, wenn der Reihenfolge-Vorschlag nicht passt:

```bash
swiftc -parse-as-library -o /tmp/dump-cells Tools/dump-cells.swift Packages/TaKaCore/Sources/TaKaCore/SheetOrder.swift
/tmp/dump-cells pfad/zum/bogen.pdf 4 2
```

Ausgabe: für jedes Feld die ersten Zeilen und die gefundene Abschnittsnummer, danach die vorgeschlagene Reihenfolge. `4 2` sind Spalten und Zeilen des Rasters.

## Grundsätze

- **Offline zuerst**: keine Netzwerkzugriffe, keine Analyse, keine Fremd-SDKs. Das Datenschutz-Manifest (`PrivacyInfo.xcprivacy`) muss dazu passen.
- **Einsteigerfreundlich**: große Tippflächen, klare Texte, nichts, was man erst lernen muss.
- **Inhalte belegen**: siehe [Karten schreiben](Karten-schreiben#regeln-für-inhalte).

## Beitragen

1. Repository forken, Branch anlegen.
2. Änderung machen, Tests laufen lassen, in der App prüfen.
3. Pull Request mit kurzer Beschreibung, bei Inhalten mit Quelle.
