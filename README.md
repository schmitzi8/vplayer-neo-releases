# VPlayer Neo

Videos von C7K/AMR-Fahrzeugrekordern (IMF) und Nextbase 522GW (MP4) auf dem eigenen Gerät ansehen und exportieren.

## Downloads

[Alle Desktop-Pakete und Prüfsummen](https://github.com/schmitzi8/vplayer-neo-releases/releases/latest) · [Neuerungen in 1.5.1](https://github.com/schmitzi8/vplayer-neo-releases/releases/tag/v1.5.1)

| System | Installation |
| --- | --- |
| Windows 10 oder 11, 64 Bit | Das Setup mit der Endung `.exe` ausführen. Es ist nicht digital signiert, Windows kann deshalb vor einem unbekannten Herausgeber warnen. |
| macOS ab 12, Intel oder Apple Silicon | DMG öffnen und VPlayer Neo nach „Programme“ ziehen. Die App ist signiert und von Apple notarisiert. |
| Linux x86-64 | DEB für Ubuntu ab 24.04 oder Debian ab 13 verwenden. Alternativ das Archiv entpacken und `./vplayer-neo` starten. Beide benötigen glibc ab 2.39 und eine grafische Sitzung mit X11 oder Wayland. Für den Ton von Nextbase-Aufnahmen wird `/usr/bin/ffplay` benötigt (Paket `ffmpeg`). |
| Android ab 11 | Android 1.5.1 ist noch nicht im Play Store freigegeben. [Datenschutzerklärung](Android-Privacy.md) |

VPlayer Neo kann am Computer beim Start nach Updates suchen. Download und Installation beginnen erst nach Ihrer Bestätigung. Fehlt diese Funktion in einer älteren Version für macOS oder Linux, installieren Sie einmal das aktuelle Paket von Hand.

### Download prüfen

Legen Sie das Paket und die zugehörige `.sha256`-Datei in denselben Ordner und öffnen Sie dort ein Terminal. Für Windows und macOS gibt es je eine Prüfdatei, für die beiden Linux-Pakete eine gemeinsame.

Windows (PowerShell), das Ergebnis muss `True` lauten:

```powershell
(Get-FileHash .\VPlayerNeo-Setup-1.5.1.exe -Algorithm SHA256).Hash -eq (Get-Content .\VPlayerNeo-Setup-1.5.1.exe.sha256).Split(' ')[0]
```

macOS, die zweite Zeile prüft zusätzlich Signatur und Notarisierung und muss `accepted` und `source=Notarized Developer ID` melden:

```bash
shasum -a 256 -c VPlayer-Neo-1.5.1-macOS.dmg.sha256
spctl --assess --type open --context context:primary-signature --verbose VPlayer-Neo-1.5.1-macOS.dmg
```

Linux, ein einzelnes Paket genügt:

```bash
sha256sum -c --ignore-missing vplayer-neo-1.5.1-linux-x86_64.sha256
```

Die Prüfsummen erkennen beschädigte Downloads. Sie liegen im selben Release wie die Pakete und belegen deshalb nicht deren Herkunft. Eigene Signaturdateien gibt es für die Pakete bisher nicht.

## Bedienungsanleitung 1.5.1

**[PDF öffnen · 30 Seiten](Handbuch/1.5.1/VPlayer-Neo-Bedienungsanleitung-Dornburg-Reisen.pdf)**  ·  **[PDF und HTML als ZIP herunterladen](https://github.com/schmitzi8/vplayer-neo-releases/raw/597d4d928458a003ca1e6c3453f20bf71c8291df/Handbuch/1.5.1/VPlayer-Neo-1.5.1-Handbuch.zip)**

Entpacken Sie das ZIP vollständig. Öffnen Sie `index.html` neben dem Ordner `img`. Die Anleitung funktioniert offline. Das Inhaltsverzeichnis führt direkt zu den Kapiteln. Die Originalbilder öffnen sich per Klick.

| Aufgabe | Seite |
| --- | ---: |
| In fünf Schritten vom Rekorder zur MP4 | 3 |
| Installation am Computer, Smartphone oder Tablet | 4–8 |
| Kameras, Zeitleiste und Karte bedienen | 9–14 |
| Bilder, Video und Messwerte sichern | 15–21 |
| Probleme prüfen und Updates installieren | 22–26 |
| Nextbase 522GW öffnen, Front und Heck vergleichen, Ton und Daten prüfen | 27–30 |

## Erste Schritte mit einer Nextbase 522GW

1. Schließen Sie die SD-Karte über einen Kartenleser an. Brechen Sie Angebote zum Formatieren oder Reparieren ab.
2. Wählen Sie am Computer **Rekorder** oder öffnen Sie über **Ordner** das Verzeichnis `DCIM`. Auf Android verwenden Sie die Dateiauswahl. Lassen Sie die Dateinamen unverändert.
3. Prüfen Sie Datum und Uhrzeit. CH1 zeigt die Front, CH2 das Heck. Orange kennzeichnet geschützte Aufnahmen.
4. Bei einfacher Vorwärtsgeschwindigkeit können Sie vorhandenen Ton zuschalten. Exportierte Videos bleiben stumm. Bewahren Sie das Original auf.

Die Onlinekarte ist bei neuen Profilen eingeschaltet. Für eine Offline-Sichtung schalten Sie unter **Einstellungen → Allgemein** die Option **Karte aus dem Internet laden** aus. Aufgezeichnete GPS-Daten bleiben lokal sichtbar, sofern die Aufnahme gültige Positionen enthält.

Bitte veröffentlichen Sie keine Aufnahmen, Geräteseriennummern, Koordinaten oder ungeprüften Diagnoseprotokolle in öffentlichen Fehlermeldungen. Das [Meldeformular](https://github.com/schmitzi8/vplayer-neo-releases/issues/new/choose) enthält dazu eine Checkliste.
