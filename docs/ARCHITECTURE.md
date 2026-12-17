# Architektur (Vorschlag)

Sprache: **Rust**. Grafik: **wgpu** (Vulkan, DirectX 12, Metal). Lizenz: AGPL-3.0-only.

| Baustein | Aufgabe |
|----------|---------|
| `orw-core` | Installation finden, Konfiguration, Routenkatalog |
| `orw-vfs` (neu) | Einheitlicher Lesezugriff auf `.ap`-Archive und lose Dateien, nur lesend |
| `orw-formats` (neu) | Parser für Gleisnetz, Szenerie, Modelle, Texturen, Blueprints |
| `orw-engine` | Simulation, Kachel-Streaming (Arbeitsthreads), Renderer |
| `orw-script` (neu) | Lua-Host für Fahrzeug-, Signal- und Szenario-Skripte |
| `orw-launcher` (neu) | Eigener Launcher (Tauri mit Web-Oberfläche wie bei openOMSI), startet die Engine |
| `orw-catalog-cli` | Kommandozeilenwerkzeug für Katalog und Dump |

Grundsätze: Spieldateien werden nie verändert; nichts davon wird kopiert oder weiterverteilt; jeder Parser hat Tests mit selbst erzeugten Mini-Dateien.

## Plattformen

Windows, Linux (auch Steam Deck), macOS, jeweils x86_64 und ARM64. Nur plattformübergreifende Bibliotheken (wgpu, winit, Tauri). Pfade und Dateinamen müssen mit Groß-/Kleinschreibung und Windows-Pfaden umgehen können, weil die Spieldaten oft von Windows stammen.
