# Grbl: from a binary image to data flow diagrams

815 linked PDF pages of data flow diagrams, produced from the stripped binary of real firmware: Grbl v1.1h, the CNC motion controller for the ATmega328P.

    binary (29,738 bytes)  ->  disassembly  ->  parser  ->  data flow diagrams

The tools worked from the binary alone. The C source was used afterwards, as the answer key.

## How to view

1. Download the repository (**Code > Download ZIP**) or clone it.
2. Open `pdf/Page_1.pdf` in Adobe Acrobat Reader.
3. Click a process to open its page. Keep all the PDFs in one folder, because the links go from file to file. GitHub's own PDF viewer does not follow them.

Routines are labelled by address (for example `sub_6E50`), because a stripped binary has no names.

## Why this test matters

- **It is real firmware.** Grbl is widely used to drive CNC machines, and it was not written to suit these tools.
- **It starts with no help from the source.** No symbols, no debug information, no C code.
- **It is compiler-optimised code.** With link-time optimisation, many functions are merged into their callers, so the structure must be recovered from what is actually in the program.
- **The answer is known.** Because the source is public, the results can be checked rather than taken on trust.
- **It is deterministic.** The links come from analysis of the instructions, not from a language model's guess.

## What was checked

These checks were run on the parser output before data flow compression:

| What was checked | In the program | In the parser output |
|---|---|---|
| Calls and jumps between routines | 413 | 410 directly, 3 as interrupt links, 0 missing |
| Reads and writes of shared variables | 191 | 191 |
| Interrupt links | 6 | 6 |

Interrupt service routines are not called by any instruction, so their six places in the hierarchy were supplied in a link file.

## Data flow compression

The pages here use compressed data flow, which groups data passed between routines into packages. It reduces the lines in the diagrams from 322,296 to 97,975.

## What is in this folder

| Folder | Contents |
|---|---|
| `pdf/` | The data flow diagrams, starting at `Page_1.pdf` |
| `binary/` | The program analysed |
| `disassembly/` | The listing recovered by UniversalDisassembler |
| `source/` | The Grbl source and Makefile for the binary |

## Licence and attribution

Grbl is copyright (c) Sungeun K. Jeon / Gnea Research LLC, Simen Svale Skogsrud and Jens Geisler, and is free software under the **GNU General Public License, version 3 or later**. It comes with **no warranty**. The full text is in [LICENSE](LICENSE), and individual source files carry their own notices.

Everything in this folder is Grbl or is derived from it (December 2026: compiled, disassembled and diagrammed), and is distributed under that same licence. This takes precedence over the licence at the root of the repository, which does not apply to this folder.

**Corresponding source:** `source/` holds the source and Makefile. The binary was built from the Grbl release tag `v1.1h.20190825` (<https://github.com/gnea/grbl>) with avr-gcc 7.3.0 and the project's flags, including link-time optimisation. It is not byte-identical to the official release hex file.

The analysis tools are by Steve Whiseant, Knowledge Discovery System. They are not part of this folder and are not covered by this licence.

This project is not affiliated with or endorsed by the Grbl authors.
