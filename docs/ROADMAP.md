# Roadmap

**Ziel:** vollständiger Ersatz-Client für Train Simulator Classic (RailWorks) mit eigenem Launcher, nach dem Vorbild von [openOMSI](https://openomsi.org/). Du brauchst weiterhin deine eigene Installation. Das Projekt liefert keine Spielinhalte. Details: [LEGAL.md](LEGAL.md), [ARCHITECTURE.md](ARCHITECTURE.md).

**Entscheidungen:** AGPL-3.0 · von Anfang an alle gängigen Plattformen: Windows, Linux (inkl. Steam Deck), macOS, jeweils Intel/AMD und ARM · Startstrecke **Ringbahn Berlin** (danach Südast).

| Meilenstein | Inhalt | Fertig, wenn |
|-------------|--------|--------------|
| **M0** (erledigt) | Installation finden, Routenkatalog, CI | `orw-catalog routes` funktioniert |
| **M1** Dateien lesen | `orw-vfs`: `.ap`-Archive und lose Dateien nur lesend; Dump-Werkzeug | Ringbahn-Dateiliste lässt sich vollständig auslesen |
| **M2** Strecke sehen | Parser für Gleisnetz, Szenerie, Modelle, Texturen; Fenster mit Gleisen als Drahtgitter, dann mit Objekten | Ringbahn Berlin ist als Szene sichtbar (Kamerafahrt) |
| **M3** Launcher | Eigener Launcher: Installation wählen, Strecken/Fahrzeuge/Szenarien anzeigen, Start, Einstellungen, Updates über GitHub Releases | Launcher startet die Ansicht aus M2 |
| **M4** Fahren | Fahrphysik, ein Fahrzeug, Bedienung, Lua-Host (schrittweise) | Freifahrt mit einem Fahrzeug auf der Ringbahn |
| **M5** Leistung | Mehrere Prozessorkerne, Streaming der Kacheln, Ziel 60 FPS @ 1080p ([BENCHMARKS.md](BENCHMARKS.md)) | Ringbahn und Südast erreichen das Ziel, auch nachts |
| **M6** Signale und Szenarien | Signale, Bremsen, Szenarien | Ein Ringbahn-Szenario ist spielbar |
| **M7** Breite | Alle eigenen Strecken, Workshop-/Drittpakete, [COMPAT_MATRIX.md](COMPAT_MATRIX.md) wächst | Community-getriebene Abdeckung |
| **M8** Neuzeit | Optional: bessere Grafik, Mehrspieler, Editor, VR, Handy/Tablet | Ein Vorhaben pro Release |

**Plattformen ab dem ersten Tag:** Die Testläufe (CI) bauen und prüfen bei jeder Änderung Windows (Intel/AMD und ARM), Linux (Intel/AMD und ARM) und macOS (Apple-Chip und Intel). Das Steam Deck läuft als normales Linux (Intel/AMD). Ein Paket dafür (z. B. Flatpak) kommt mit dem Launcher in M3. Keine Funktion wird gebaut, die nur auf einem System geht.

Fortschritt wird in GitHub-Issues mit Label `milestone:M1` usw. verfolgt.
