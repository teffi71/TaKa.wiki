# Werkzeuge

Beide Werkzeuge findest du in der Kartenliste unter **Werkzeuge**.

## Buchstabier-Helfer

Wort oder Namen eingeben – jeder Buchstabe erscheint mit seinem Buchstabierwort. Oben wählst du die **Buchstabiertafel**:

- **Inland (BOS)** – die im BOS-Funk übliche Tafel nach DIN 5009 (Fassung 1983). „Sch“ und „Ch“ werden als eigene Laute buchstabiert, Umlaute und ß haben eigene Wörter.
- **ICAO/NATO** – international. Umlaute gibt es dort nicht; sie werden in zwei Buchstaben zerlegt (Ä = A E, ß = S S).

Beispiel „Fischer“:

| Tafel | Ergebnis |
|---|---|
| Inland (BOS) | Friedrich – Ida – Schule – Emil – Richard |
| ICAO/NATO | Foxtrot – India – Sierra – Charlie – Hotel – Echo – Romeo |

Unter **Zum Durchsprechen** steht die ganze Folge in einer Zeile. Ziffern werden mitbuchstabiert (BOS: „zwo“ statt „zwei“). Leerzeichen, Bindestriche und Satzzeichen werden übersprungen.

## DTG-Rechner

Zwei Richtungen:

**Datum → DTG**: Datum und Uhrzeit wählen und darunter das Format: **Lokal**, **Lokal + Zone** oder **UTC (Zulu)**. Die DTG erscheint darunter.

**DTG → Klartext**: eine DTG eintippen, z. B. `121530Adec26`. Erlaubt sind:

| Länge | Beispiel | Bedeutung |
|---|---|---|
| 6 Zeichen | `121530` | Tag und Uhrzeit; Monat und Jahr werden als aktuelle angenommen |
| 11 Zeichen | `121530dec26` | ohne Zonenbuchstaben – gilt als Ortszeit des Geräts |
| 12 Zeichen | `121530Adec26` | mit Zonenbuchstaben – wird in deine Ortszeit umgerechnet |

Monate werden mit den **englischen** Kürzeln geschrieben: `jan feb mar apr may jun jul aug sep oct nov dec`. Ungültige Angaben (z. B. 31. April) meldet der Rechner.
