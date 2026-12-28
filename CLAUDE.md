# Project rules

A guitar distortion pedal based on the ProCo Rat, designed in KiCad. This is a portfolio piece for hardware internships.

## Who does what

- I draw the schematic and route the PCB myself.
- Claude reviews, runs ERC/DRC with `kicad-cli`, exports files and helps with docs.
- Explain problems you find and let me fix them.
- Don't edit KiCad files unless I ask.

## Writing

- Keep writing simple and in my voice.
- Only claim what I actually did.
- Don't invent results, measurements, photos, problems or log entries.
- I write the README prose myself. Leave the "WRITE HERE" prompts for me to fill in.
- Only check off a status item in the README when I say it's done.

## Commits

- Commit under my name only.
- No `Co-Authored-By` or "Generated with Claude" lines in commits or PRs.

## Tools

- KiCad 10.0.8. `kicad-cli` is not on PATH, so use `"C:\Program Files\KiCad\10.0\bin\kicad-cli.exe"`.
- Ask me before installing anything.

## Folders

- `docs/`: hand sketches, calculations, datasheet links
- `simulation/`: LTspice files, with plots in `plots/`
- `hardware/`: KiCad project, with `symbols/`, `footprints/` and `gerbers/`
- `bom/`: `bom.csv`
- `test/`: scope shots and `results.csv`
- `media/`: photos, renders, sound clips
- `log.md`: dated build log. Each entry has what I did, what broke, why, next step
