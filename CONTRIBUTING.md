# Contributing to OpenRailWorks

Thank you for helping build an openOMSI-style runtime for Train Simulator Classic.

## Principles

- **No game content** in pull requests (no DLC assets, `.ap` dumps, or DTG binaries).
- **Read-only** access to the user's RailWorks folder; never patch the original install.
- Small, reviewable changes per subsystem (catalog, streaming, Lua, signals, …).

## Clean-Room-Regel (verbindlich)

OpenRailWorks ist eine unabhängige Neuentwicklung. Damit das so bleibt:

- **Erlaubt:** Dateien der **eigenen, legal erworbenen** Installation ansehen (Hex-Editor, eigene Testprogramme), Verhalten im Spiel beobachten, öffentlich dokumentierte Formate und Fachliteratur nutzen.
- **Verboten:** Code oder Assets von Dovetail Games oder Dritten kopieren; Disassembly/Decompile der Spiel-Programmdateien als Vorlage für Code; geleakte oder inoffizielle Quelltexte, Spiel-Dumps oder Dokumente unter NDA.
- Jede Format-Beschreibung in `docs/FORMATS.md` muss **eigene Beobachtung** sein. Gib in der PR an, wie du sie gewonnen hast (z. B. „Hex-Vergleich zweier eigener Dateien").
- Wer Spielcode eingesehen hat (außerhalb des Erlaubten), schreibt für diesen Bereich **nicht** mit.
- Testdaten im Repo: nur **selbst erzeugte, winzige Fixtures**, nie Auszüge aus echten Spieldateien.

Mit deiner PR bestätigst du, dass du diese Regel eingehalten hast.

## Development setup

```bash
git clone <your-fork>
cd openrailworks
rustup toolchain install stable
cargo test --workspace
cargo run -p orw-catalog -- doctor --railworks-path /path/to/RailWorks
```

## Compatibility matrix

When you fix or test a route, add a row to [docs/COMPAT_MATRIX.md](docs/COMPAT_MATRIX.md)
or attach `orw-catalog routes --json` output in the issue (no copyrighted assets).

## Issues

Use the bug template and include:

- OpenRailWorks version / git SHA
- Route and scenario (if applicable)
- TSC build
- Steps, logs, and whether the problem reproduces in **original TSC**

## Arbeitsweise und Branches (Monorepo)

Alles liegt in **einem** Repository (Monorepo, siehe [docs/MONOREPO.md](docs/MONOREPO.md)).

1. **Zuerst Entwicklung:** Jede Änderung geht auf einem Feature-Branch (von `develop`) als Pull Request nach **`develop`**. Wie bei „Wer wird Millionär“ wird ein PR nach `develop` gemergt, sobald die CI auf allen Plattformen grün ist. Das darf der Agent selbst tun, damit Georg den Stand sofort testen kann.
2. **Release nur mit ausdrücklichem Okay des Projektinhabers (Georg):** Der Branch **`release`**, Tags `v*` und jede Veröffentlichung (GitHub Release, Installer, Ankündigung) passieren **nie** ohne dieses Okay. Ein Agent oder Mitwirkender löst das nie selbst aus.
3. Promotion nur über einen PR `develop` → `release`, den der Projektinhaber freigibt (siehe [docs/GIT_WORKFLOW.md](docs/GIT_WORKFLOW.md)).
4. Freigabe in drei Stufen: siehe [docs/RELEASE_FREIGABE.md](docs/RELEASE_FREIGABE.md).
5. Arbeit folgt der Reihenfolge in [docs/ROADMAP.md](docs/ROADMAP.md) (Meilensteine M1, M2, ...) und den Issues mit Label `milestone:Mx`.

## License

Contributions are licensed under **AGPL-3.0-only**, same as the project.
