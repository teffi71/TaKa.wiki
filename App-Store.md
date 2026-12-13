# App Store

Wie eine Version von TaKa in den App Store kommt. Die ausführliche Klick-für-Klick-Anleitung mit den Store-Texten steht in [`RELEASE-CHECKLIST.md`](https://github.com/teffi71/TaKa/blob/main/RELEASE-CHECKLIST.md).

## Kurzfassung

1. **Version erhöhen** in `project.yml`: `MARKETING_VERSION` (z. B. 1.0.1) und `CURRENT_PROJECT_VERSION` (Build-Nummer, muss bei jedem Upload steigen). Danach `xcodegen generate`.
2. **Prüfen**: CI grün, App auf iPhone und iPad getestet, auch im Nachtmodus.
3. **Archivieren**: Xcode → Ziel **Any iOS Device (arm64)** → **Product → Archive**.
4. **Hochladen**: **Distribute App → App Store Connect → Upload**.
5. **TestFlight** (optional): Build auf eigenen Geräten testen.
6. **App Store Connect**: neue Version anlegen, Build wählen, „Neu in dieser Version“ ausfüllen, Bildschirmfotos bei Bedarf erneuern.
7. **Zur Prüfung einreichen.**

## Was sich selten ändert

| Punkt | Stand |
|---|---|
| Bundle-ID | `org.gliessmann.taka` |
| Kategorie | Nachschlagewerke, zweitens Dienstprogramme |
| Preis | kostenlos |
| Datenschutz | „Keine Daten erfasst“, Richtlinie unter [teffi71.github.io/TaKa/privacy](https://teffi71.github.io/TaKa/privacy) |
| Verschlüsselung | `ITSAppUsesNonExemptEncryption = false`, keine Exportfrage |
| Altersfreigabe | 4+ |

Wenn die App Netzwerkzugriff, Tracking oder neue Datenarten bekäme, müssten Datenschutz-Manifest, Datenschutzseite und die Angaben in App Store Connect angepasst werden.
