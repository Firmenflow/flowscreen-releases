# FlowScreen Releases

Offizielle Downloads und Updates für **FlowScreen**, das kostenlose Screenshot- und Bild-Tool für Windows 10 und 11 von [Manuel Landeck / Firmenflow](https://www.firmenflow.de/).

- **Produktseite (Deutsch):** [https://flowscreen.pro/](https://flowscreen.pro/)
- **Windows Snipping Tool Alternative (DE):** [https://flowscreen.pro/snipping-tool-alternative](https://flowscreen.pro/snipping-tool-alternative)
- **English Product Page:** [https://flowscreen.pro/en](https://flowscreen.pro/en)
- **Snipping Tool Alternative (EN):** [https://flowscreen.pro/en/snipping-tool-alternative](https://flowscreen.pro/en/snipping-tool-alternative)

Dieses Repository enthält die fertigen Installationspakete und Metadaten (`latest.yml`) für automatische Updates. FlowScreen steht ab Version 1.4.1 unter der MIT-Lizenz.

## Download (v1.5.0, kostenlos)

| Variante | Datei | Größe | Für wen? |
| --- | --- | --- | --- |
| **Setup** | `FlowScreen-Setup-1.5.0.exe` | 86,4 MB | Fester Büro-PC mit Startmenü-Eintrag, Drucktaste und Update-Prüfung per Klick |
| **Portable** | `FlowScreen-Portable-1.5.0.exe` | 86,0 MB | Firmen-Laptop ohne Admin-Rechte oder USB-Stick, läuft ohne Installation |

- Direkt laden: [Setup (.exe)](https://flowscreen.pro/download) · [Portable (.exe)](https://flowscreen.pro/download?typ=portable)
- Alle Releases und Release-Notes: [Releases-Seite](https://github.com/Firmenflow/flowscreen-releases/releases)

## Geprüft sauber (v1.5.0)

| Datei | SHA-256 | VirusTotal |
| --- | --- | --- |
| `FlowScreen-Setup-1.5.0.exe` | `e8c38cf337e723bf0cafe2dc0f51f86513cf09ff070fa6913bf7e8044117b5e8` | [0 von 66 Scannern](https://www.virustotal.com/gui/file/e8c38cf337e723bf0cafe2dc0f51f86513cf09ff070fa6913bf7e8044117b5e8) |
| `FlowScreen-Portable-1.5.0.exe` | `5a611fa6ef2c071824081fe2fa6effe3e7d84098bfcb5d97f163456b6e810bdd` | [0 von 66 Scannern](https://www.virustotal.com/gui/file/5a611fa6ef2c071824081fe2fa6effe3e7d84098bfcb5d97f163456b6e810bdd) |

Selbst prüfen in PowerShell:

```powershell
Get-FileHash ~/Downloads/FlowScreen-Setup-1.5.0.exe -Algorithm SHA256
```

Stimmt der Hash exakt überein, liegt das unveränderte Original vor.

## Was kann FlowScreen?

- **1-Klick Canvas-Mockups:** Browser-, iPhone- und Tablet-Rahmen, Farbverläufe, Eckenrundung, Schlagschatten und eigenes Wasserzeichen
- **Automatischer Schrittzähler:** Nummerierte Schritte für Anleitungen, Doku und Bugreports
- **DSGVO-Zensur:** Mosaik, Weichzeichner und schwarzer Balken entfernen Kundendaten und Passwörter dauerhaft aus dem exportierten Bild
- **Lupen-Werkzeug & Farbpipette:** Zoom-Spotlight und direktes Kopieren von Hex-Farbwerten
- **Vektor-Editor:** Pfeile, Rahmen, Kreise und Text bleiben nachträglich verschiebbar
- **Bild-Komprimierer & Format-Konverter (ab v1.5.0):** Zielgröße (z. B. 100 KB, 250 KB, 500 KB, 1 MB), Stapelverarbeitung per Drag & Drop bis 500 Bilder, Auto-Ordner-Überwachung sowie Export als PNG, JPEG, WebP, AVIF, TIFF, GIF, BMP oder ICO
- **100 % lokal:** Läuft ohne Konto, ohne Cloud-Upload und ohne Abo

## Hinweis beim ersten Start (Windows SmartScreen)

Da FlowScreen noch nicht mit einem kostenpflichtigen Herstellerzertifikat signiert ist, kann Windows beim ersten Start eine SmartScreen-Meldung zeigen. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**. Die Dateien lassen sich oben direkt per SHA-256 und VirusTotal prüfen.

## Updates

FlowScreen prüft höchstens einmal am Tag über dieses Repository auf neue Versionen und meldet verfügbare Updates in der App. Alle Änderungen stehen auf der [Releases-Seite](https://github.com/Firmenflow/flowscreen-releases/releases).

## Anbieter und Rechtliches

FlowScreen stammt von [Manuel Landeck / Firmenflow](https://www.firmenflow.de/), Wesel am Niederrhein. [Impressum](https://www.firmenflow.de/impressum) · [Datenschutzerklärung](https://www.firmenflow.de/datenschutz)
