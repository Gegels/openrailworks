# Freigabe in drei Stufen

Georg entscheidet. Ein Agent startet **kein** Beta und **kein** Release ohne ausdrückliche Anweisung.
(Gleiches Verfahren wie im Projekt „Wer wird Millionär“; dort heißen die Branches `development`/`main`, hier `develop`/`release`.)

| Stufe | Was | Wer löst aus |
|-------|-----|--------------|
| **1. Entwicklung** (Standard) | Änderungen landen per PR auf `develop`, Merge bei grüner CI auf allen Plattformen. Georg testet den `develop`-Stand selbst (Selbstbau mit `cargo`, später Launcher-Nightly). Keine Endnutzer. | Agent |
| **2. Beta** | Vorabversion als GitHub *Pre-release* (Tag `vX.Y.Z-beta.N`). | nur auf Georgs Wort „Beta“ |
| **3. Release** | PR `develop` → `release`, Tag `vX.Y.Z`, GitHub Release mit Paketen für alle Plattformen. | nur auf Georgs Wort „Release“ |

Kurz: Lokal fertig → `develop` → Georg testet → **„Release“** → `release` + Tag.
