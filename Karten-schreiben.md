# Karten schreiben

Die mitgelieferten Karten sind Markdown-Dateien im Ordner [`Cards/`](https://github.com/teffi71/TaKa/tree/main/Cards). Neue Karten und Korrekturen sind willkommen – als Pull Request oder, wenn dir Git fremd ist, als Text in einem [Issue](https://github.com/teffi71/TaKa/issues).

## Regeln für Inhalte

1. **Nur öffentliche Quellen.** Jede Aussage muss sich mit einer öffentlich zugänglichen Quelle belegen lassen. Jede Karte endet mit einer Seite **Quellen**.
2. **Eigene Worte.** Keine Texte, Tabellen oder Grafiken aus anderen Apps, gedruckten Taschenkarten, Handbüchern oder dem THW-Extranet übernehmen. Zusammenfassen, nicht abschreiben.
3. **Grafiken nur mit freier Lizenz** (z. B. CC0 oder CC BY), mit Herkunft in den Quellen.
4. **Regionales kennzeichnen.** Was nur für ein Land, eine Organisation oder einen Funkverkehrskreis gilt, als solches benennen.
5. **Kurz.** Eine Karte ist eine Taschenkarte, kein Lehrbuch. Lieber eine Tabelle als drei Absätze.

Mit einem Beitrag stimmst du zu, dass er unter den [Lizenzen](Lizenz) des Projekts veröffentlicht wird.

## Aufbau einer Karte

```markdown
---
id: beispiel
title: Beispielkarte
subtitle: Eine Zeile für die Kartenliste
order: 50
category: grundlagen
icon: book
updated: 2026-12-13
---

# Erste Seite

Text der ersten Seite.

# Zweite Seite

…

# Quellen

- Herausgeber: *Titel*, Ausgabe, Datum. [Website](https://example.org)
```

### Kopfbereich

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `id` | ja | eindeutiger Name, **gleich dem Dateinamen** ohne `.md` |
| `title` | ja | Titel in der Liste und im Kopf der Karte |
| `subtitle` | nein | eine Zeile unter dem Titel |
| `order` | ja | Sortierung in der Liste (kleiner = weiter oben) |
| `category` | ja | `grundlagen`, `funk`, `technik` oder `info` – bestimmt Abschnitt und Farbe |
| `icon` | ja | Name eines [SF Symbols](https://developer.apple.com/sf-symbols/), z. B. `clock`, `lasso` |
| `updated` | nein | Stand der Karte, `JJJJ-MM-TT` |

### Seiten

Jede Zeile, die mit `# ` beginnt, startet eine neue Seite. Der Text dahinter ist der Seitentitel im Inhaltsverzeichnis.

### Elemente

| Markdown | Ergebnis |
|---|---|
| `## Überschrift`, `### Unterüberschrift` | Zwischenüberschriften in der Kartenfarbe |
| Leerzeile zwischen Absätzen | Absätze |
| `- Punkt` oder `* Punkt` | Aufzählung |
| `1. Schritt` | nummerierte Liste |
| `**fett**`, `*kursiv*`, `` `Code` `` | Hervorhebung |
| Tabelle mit `\|` und Trennzeile `\|---\|` | Tabelle mit Zebrastreifen; alle Zeilen brauchen gleich viele Spalten |
| `> [!MERKE] Text` | blauer Hinweis „Merke“ |
| `> [!ACHTUNG] Text` oder `> [!WARNUNG] Text` | roter Warnhinweis „Achtung“ |
| `> [!BEISPIEL] Text` | Beispiel, z. B. ein Funkspruch |
| `> Text` ohne Marke | Hinweis wie „Merke“ |
| `[Titel](https://…)` in einer Aufzählung | Link als Knopf mit ↗, öffnet den Browser |
| `![Bildunterschrift](images/ordner/bild.png)` | Bild; mehrere Bildzeilen direkt untereinander werden ein Raster |

### Links

Links gehören am besten an den **Anfang eines Aufzählungspunkts**, gefolgt von einem Gedankenstrich und einer kurzen Beschreibung:

```markdown
- [Funkalphabet-Trainer](https://example.org/trainer) – Buchstabieren üben, mit Sprachausgabe.
```

So erscheinen sie als gut tippbarer Knopf und lösen kein Blättern aus.

### Bilder

- Ablage unter `Cards/images/<thema>/`, Dateinamen nur mit `a–z`, `0–9` und `-`.
- PNG mit weißem oder transparentem Hintergrund, etwa 512 px groß.
- Jedes Bild braucht eine **Bildunterschrift**; sie ist auch durchsuchbar.
- Pfade sind relativ zu `Cards/`; `..` und absolute Pfade sind nicht erlaubt.

## Prüfen

Die Tests prüfen jede Karte automatisch:

- `id` gleich Dateiname, `icon` vorhanden, gültige Kategorie
- letzte Seite heißt **Quellen** (außer „Über TaKa“)
- alle Tabellenzeilen haben gleich viele Spalten
- jedes Bild existiert und hat eine Bildunterschrift

Lokal ausführen (Mac oder Linux mit Swift):

```bash
swift test --package-path Packages/TaKaCore
```

Bei einem Pull Request laufen die Tests ohnehin in der CI. Danach die Karte in der App auf dem iPhone oder im Simulator ansehen: passt sie auf den Bildschirm, ist sie im Nachtmodus lesbar?
