# Grbl: from a binary image to data flow diagrams

815 linked PDF pages of data flow diagrams, produced from the stripped binary of real firmware: Grbl v1.1h, the CNC motion controller for the ATmega328P.

    binary (29,738 bytes)  ->  disassembly  ->  parser  ->  data flow diagrams

The tools worked from the binary alone. The C source was used afterwards, as the answer key.

## How to view

**Online:** open [full data flow](https://knowledgediscoverysystem.github.io/Knowledge-Discovery-System/grbl-binary-to-dfd/pdf/Page_1.pdf) or [compressed data flow](https://knowledgediscoverysystem.github.io/Knowledge-Discovery-System/grbl-binary-to-dfd/pdf-compressed/Page_1.pdf) and click through in your browser. Each diagram page links to its other version.

**Offline:** download [grbl-dfd-full.zip](https://github.com/KnowledgeDiscoverySystem/Knowledge-Discovery-System/releases/latest/download/grbl-dfd-full.zip) or [grbl-dfd-compressed.zip](https://github.com/KnowledgeDiscoverySystem/Knowledge-Discovery-System/releases/latest/download/grbl-dfd-compressed.zip), unzip it, and open `Page_1.pdf` in Adobe Acrobat Reader.

The PDFs stored in this repository use web links, so use the ZIPs above for offline reading.

## How to navigate

| To | Do this |
|---|---|
| Zoom in | **Command + Plus** (Mac) or **Ctrl + Plus** (Windows), or pinch outward on a trackpad |
| Zoom out | **Command + Minus** (Mac) or **Ctrl + Minus** (Windows), or pinch inward |
| See the whole page again | **Command + 0** (Mac) or **Ctrl + 0** (Windows) |
| View at actual size, for reading names | **Command + 1** (Mac) or **Ctrl + 1** (Windows) |
| Open the page behind a process or off-page box | Click the box |
| See the source code of a process | Click the small note icon at the top left of its box, where there is one |
| See what a dataflow carries | Click the name on the line. A "Data packages" page opens; find the bold heading with that name |
| Return from a "Data packages" page | Click **< Back to diagram** at the top left |
| Go back to where you were, at the same zoom | In a browser use Back. In Acrobat use Previous View: **Command + Left Arrow** (Mac) or **Alt + Left Arrow** (Windows) |
| Read a very large page | It opens on an overview. Click an area or a tab to see that section, and the **Overview** tab to return |

Package names are not underlined or coloured; the pointer changes when it is over one. Two lines can have the same name and carry different items. In `pdf/`, every data item is named on its own line, and clicking a name lists everything passed between those two boxes. Lines carrying only control are not clickable.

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

## Full and compressed data flow

The main pages, in `pdf/`, show every data item by name. A second set, in `pdf-compressed/`, groups the data passed between routines into packages, which reduces the lines in the diagrams from 322,296 to 97,975. It is easier to read: click a package name to see a list of what it carries.

## What is in this folder

| Folder | Contents |
|---|---|
| `pdf/` | The full data flow diagrams, starting at `Page_1.pdf` |
| `pdf-compressed/` | The same program with compressed data flow |
| `binary/` | The program analysed |
| `disassembly/` | The listing recovered by UniversalDisassembler |
| `source/` | The Grbl source and Makefile for the binary |

## Licence and attribution

Grbl is copyright (c) Sungeun K. Jeon / Gnea Research LLC, Simen Svale Skogsrud and Jens Geisler, and is free software under the **GNU General Public License, version 3 or later**. It comes with **no warranty**. The full text is in [LICENSE](LICENSE), and individual source files carry their own notices.

Everything in this folder is Grbl or is derived from it (December 2026: compiled, disassembled and diagrammed), and is distributed under that same licence. This takes precedence over the licence at the root of the repository, which does not apply to this folder.

**Corresponding source:** `source/` holds the source and Makefile. The binary was built from the Grbl release tag `v1.1h.20190825` (<https://github.com/gnea/grbl>) with avr-gcc 7.3.0 and the project's flags, including link-time optimisation. It is not byte-identical to the official release hex file.

The analysis tools are by Steve Whiseant, Knowledge Discovery System. They are not part of this folder and are not covered by this licence.

This project is not affiliated with or endorsed by the Grbl authors.
