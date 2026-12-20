# Project Rules — epd_g431_board (KiCad 9.0)

- Never modify `power.kicad_sch`, `*.kicad_pcb`, `*.kicad_pro`, or custom library files.
- Only make targeted edits explicitly requested; never reformat unchanged files.
- Always copy symbol definitions from the installed KiCad 9.0 `.kicad_sym` libraries — never hand-write symbol pin coordinates from memory.
- Verify every schematic edit with `kicad-cli sch erc` and report the exact output.
