# Installation

## Aus dem App Store

TaKa ist für den App Store eingereicht. Sobald die App freigegeben ist, steht der Link hier und in der [README](https://github.com/teffi71/TaKa#readme).

Voraussetzung: iPhone oder iPad mit **iOS 17** oder neuer.

## Über TestFlight (Vorabversionen)

Vor einer neuen Version kann es Testversionen über Apples App **TestFlight** geben. Wer mittesten möchte, meldet sich über ein [Issue](https://github.com/teffi71/TaKa/issues).

## Selbst bauen

Für Entwicklerinnen und Entwickler, oder wer die App ohne App Store auf dem eigenen Gerät haben möchte.

Du brauchst:

- einen Mac mit **Xcode 16** oder neuer
- [Homebrew](https://brew.sh) und **XcodeGen** (`brew install xcodegen`)
- eine Apple-ID (ein kostenloses „Personal Team“ reicht für das eigene Gerät; die App läuft dann 7 Tage und muss danach neu installiert werden)

```bash
git clone https://github.com/teffi71/TaKa.git
cd TaKa
xcodegen generate
open TaKa.xcodeproj
```

In Xcode:

1. Links das Projekt **TaKa** → Target **TaKa** → **Signing & Capabilities** → bei **Team** dein Team wählen.
2. Ist die Bundle-ID schon vergeben, eine eigene eintragen, z. B. `de.deinname.taka`.
3. iPhone per Kabel anschließen und oben als Ziel wählen.
4. **⌘R** drücken.

Beim ersten Mal fragt das iPhone nach:

- **Entwicklermodus**: Einstellungen → Datenschutz & Sicherheit → Entwicklermodus → einschalten, Neustart.
- **Entwickler vertrauen**: Einstellungen → Allgemein → VPN & Geräteverwaltung → deine Apple-ID → Vertrauen.

Mehr dazu auf der Seite [Entwicklung](Entwicklung).
