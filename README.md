<p align="center">
  <img src="assets/logo.jpg" alt="KDS Logo" width="200">
</p>

# Knowledge Discovery System (KDS) — Continuous Architecture and Requirements Recovery for Active and Legacy Software Systems

Keywords: CASE Tools, Software Architecture Recovery, Data Flow Analysis, Requirements Recovery, Legacy Software Modernization, Model Drift, Traceability Engineering, Digital Engineering, Systems Engineering, Reverse Engineering

## The Challenge Has Never Been Generating a Model

The challenge has been keeping the model synchronized with reality.

For decades, software engineering has struggled with a fundamental problem.

Architectures are documented.

Requirements are documented.

Designs are documented.

Data flows are documented.

Then the software changes.

The implementation evolves while the models, diagrams, documentation, and engineering artifacts remain frozen in time.

Eventually the documentation stops matching the system.

Engineers stop trusting it.

The model becomes a historical artifact rather than a representation of reality.

This failure mode is one of the primary reasons traditional CASE (Computer-Aided Software Engineering) environments never achieved their original promise.

Knowledge Discovery System (KDS) was created to address that problem.

Rather than treating architecture, requirements, documentation, traceability, and engineering artifacts as static deliverables, KDS continuously derives them from the implementation itself, enabling regeneration as software evolves.

**The objective is not documentation generation.**

**The objective is maintaining engineering truth.**

---

# Update, December 2026: Starting from Binary

KDS now works from a program's binary image as well as from assembly source.

**Binary → disassembly → parsed model → flowcharts and data flow diagrams**

- **270 processor variants**, covering thousands of chip part numbers, with knowledge bases for the parser and flowcharter
- **267** of them can also start from a binary image through the new disassembler (raw binary, Intel HEX and Motorola S-record)
- An automated regression test covers the binary chain for those 267

**Newly added processors include:** Intel 4004, 4040 and 8008; DEC PDP-1, PDP-8 and VAX; RCA CDP1802; TI TMS1000; Xilinx MicroBlaze; Analog Devices SHARC. See [Supported Architectures](Supported%20Architectures.md) for the list.

**Where it stands:** this is early verification. The regression test shows that results stay the same from one change to the next. Many new processors have been tested only on synthetic samples, and verification on real firmware, including data flow results, continues.

**Documentation:** 2D Diagrammer, the KDS CASE tool, generates software support documentation from the CASE model.

**Next:** real-world case studies starting from binary firmware.

If you have legacy software or firmware you are authorized to analyze and would like to try this on it, see [Contact](#contact).

---

## Demonstration: Grbl from binary to diagrams

[815 linked data flow diagram pages](grbl-binary-to-dfd/README.md) produced from the stripped binary of the Grbl CNC firmware.

---

# Evidence First

The most significant artifact currently published in this repository is a generated Data Flow Diagram (DFD) consisting of approximately **3,883 pages**.

This is not a conceptual example.

It is an actual engineering artifact generated from analysis of a real software system.

The published artifact contains:

- Recovered data flows
- Hyperlinked navigation throughout the model
- Engineering traceability structures
- Associated implementation details
- Cross-referenced engineering artifacts

Rather than describing a capability, this repository publishes generated engineering output for direct inspection.

Readers are encouraged to inspect the artifact and evaluate the results for themselves.

---

# Language-Agnostic by Design

KDS has never been an assembly-language tool that happens to work.

It is a reconstruction and optimization engine — alias consolidation, hierarchy layout, traceability generation, pagination — with a source-language parser plugged in at the front.

ARM64 assembly was the first frontend built. It is not the only one possible.

This repository now also publishes a second, independently generated artifact: a **74-page Data Flow Diagram** reconstructed directly from a real Qt/C++ desktop application, produced by a new C++ frontend (UniversalCppParser, built on Clang/libTooling) feeding the identical backend engine that produced the 3,883-page ARM64 model.

Same alias consolidation. Same Level-0 promotion of external interfaces. Same hyperlinked navigation. A different source language in, and the same kind of model out.

If anything, a high-level language is the easier case, not the harder one. Assembly carries none of its own structure — function boundaries, types, scopes, and names must all be reconstructed from raw instructions before any modeling can begin. A language like C++ already expresses most of that structure directly in the source, so a frontend for it has less to recover before the same backend takes over.

This is published as direct evidence, not a roadmap claim: see `CPP Case Model example` in this repository.

---

# Processor Support

**One engine covers all of the processors below.** Each processor has its own knowledge base describing its instructions, registers and flags, and the same KDS engine reads them all.

We have run extensive testing, though its depth varies by processor.

- **x86:** x86-64, 80386, 80486, IBM PC
- **Arm:** AArch32, ARM64
- **32/64-bit RISC and others:** MIPS, PowerPC, RISC-V, SPARC, LoongArch, SuperH, Alpha, PA-RISC, IA-64, ARC, Xtensa, TriCore, V850, RX, M32R, NDS32, AVR32, Lanai, i860, i960, Fujitsu FR
- **Motorola family and relatives:** 68000, 6809, HC12, HC16, HCS08, HD6301
- **6502 family:** 6502, 65816, M740, SPC700
- **Zilog family and relatives:** Z80, Z380, Z8, Z8002, SM83
- **8-bit microcontrollers:** 8048, 8085, 80C51, PIC, AVR, ST6, ST7, STM8, SAM8, M8C, C39, KR1878
- **Other microcontrollers and minicomputers:** 80196, 78K0, 78K0S, RL78, H8/300, H8/300H, H8/500, ST9, ST20, MSP430, PDP-11, CP1600, CR16, C166, M16, M16C, M7900, XA, MN102, MN103, F2MC-8L, F2MC-16, TLCS-90, TLCS-900
- **DSPs:** TMS320C1x, C2x, C3x, C5x, C54x, C55x, C6x, DSP56000, OakDSP, Hexagon
- **Virtual machines and bytecode:** JVM, Dalvik, .NET CIL, WebAssembly, EFI Byte Code, BPF
- **Mainframe and military:** IBM System/370, plus continued support for several legacy military processors

More processors were added in December 2026 and are in early verification. They are listed in [Supported Architectures](Supported%20Architectures.md).

---

## Flowcharts for Every Supported Processor

KDS flowcharting works with all of the assembly language variants listed above, from x86-64 and ARM64 to 8-bit microcontrollers, DSPs and virtual machine bytecode, and has been tested on all of them.

The flowcharter is processor-agnostic. It reads the same processor knowledge base as the KDS parser, including which instructions are conditional or unconditional branches. One flowcharting engine therefore serves every processor, with no separate version for each.

----

# Why This Matters

The challenge has never been creating documentation once.

The challenge has been keeping engineering knowledge synchronized with reality.

As software evolves:

- Documentation drifts
- Architecture drifts
- Requirements drift
- Traceability deteriorates

Eventually teams stop trusting the documentation because it no longer represents the software.

KDS is built around a different principle:

**Engineering knowledge should be regenerated from implementation rather than manually maintained after the fact.**

---

# What KDS Produces

Knowledge Discovery System reconstructs engineering knowledge directly from operational software systems.

Generated artifacts include:

- Software Requirements Specifications (SRS)
- Software Design Descriptions (SDD)
- Data Flow Diagrams (DFD)
- Architectural Models
- Interface Definitions
- Memory Maps
- Traceability Matrices
- Verification and Validation Artifacts
- Modernization Documentation

The resulting artifacts provide a current, traceable, and inspectable representation of the system being analyzed.

---

# The Challenge Facing Legacy Systems

Organizations responsible for long-lived software systems commonly encounter:

- Missing documentation
- Outdated documentation
- Incomplete requirements records
- Architecture diagrams that no longer match implementation
- Loss of institutional knowledge
- Increasing modernization risk

This challenge spans multiple sectors including:

- Aerospace and Avionics
- Defense Systems
- Medical Devices
- Industrial Control Systems
- Critical Infrastructure
- Long-Lifecycle Embedded Systems

In many cases, organizations are expected to maintain, certify, secure, modernize, or extend software they do not fully understand.

---

# Deterministic Reconstruction

KDS approaches that challenge differently.

Rather than relying on assumptions, recollection, tribal knowledge, or probabilistic inference, KDS derives engineering knowledge directly from the implementation itself.

The goal is to establish a traceable chain of evidence connecting:

**Implementation → Architecture → Requirements → Documentation → Verification Artifacts**

This creates engineering artifacts that can be evaluated, inspected, traced, and regenerated from the system they describe.

---

# Beyond Reverse Engineering

Traditional reverse engineering focuses on understanding how a system works.

KDS focuses on restoring and maintaining engineering understanding throughout the lifecycle of a system.

The distinction is important.

A recovered diagram is useful.

A regeneratable engineering model is transformational.

A static representation eventually becomes obsolete.

A continuously regeneratable representation can evolve alongside the software it describes.

---

# Regeneration Instead of Drift

Historically, software models and documentation suffer from drift.

Over time, engineering artifacts become increasingly disconnected from the systems they were intended to describe.

KDS replaces static documentation with a regeneration-centric approach.

When implementation changes, engineering knowledge can be regenerated from the implementation itself.

The objective is to maintain alignment between:

- Software Implementation
- Architecture
- Requirements
- Documentation
- Verification Evidence

Engineering artifacts remain useful only so long as they remain connected to reality.

---

# Reconstruction Workflow

    Legacy System
          |
          v
    Implementation Analysis
          |
          v
    Control Flow Recovery
          |
          v
    Data Flow Recovery
          |
          v
    Architectural Reconstruction
          |
          v
    Requirements Recovery
          |
          v
    Documentation Generation
          |
          v
    Traceability Generation
          |
          v
    Verification Artifacts
          |
          v
    Regeneration as the System Evolves

---

# Relevant Topics

- CASE Tools
- Software Architecture Recovery
- Legacy Software Modernization
- Requirements Recovery
- Data Flow Analysis
- Traceability Engineering
- Model-Based Engineering (MBSE)
- Digital Engineering
- Systems Engineering
- Reverse Engineering
- Software Documentation
- Verification and Validation
- Critical Systems Engineering
- Legacy Code Analysis
- Engineering Knowledge Management
- Multi-Language Reconstruction
- Language-Agnostic Modeling

---

# Repository Contents

This repository contains public information describing KDS methodology together with representative engineering artifacts.

Repository contents may include:

- Generated Data Flow Diagrams
- Architectural Models
- Traceability Structures
- Reconstruction Artifacts
- Research Material
- Technical Papers
- Conference Submissions
- Methodological Documentation

Where possible, generated artifacts are published for independent inspection.

The intent is to provide evidence of results rather than descriptions of capabilities.

---

# Engineering Philosophy

The central premise behind KDS is straightforward:

Engineering artifacts should derive from the system.

They should not depend on memory.

They should not depend on tribal knowledge.

They should not depend on documentation that stopped evolving years ago.

They should be regeneratable, inspectable, and traceable to the implementation they describe.

A model that cannot remain synchronized with reality will eventually lose credibility.

Engineering truth requires continuity between implementation and understanding.

KDS is an effort to establish and maintain that continuity.

---

# Current Areas of Focus

- Legacy Software Reconstruction
- Architecture Recovery
- Data Flow Analysis
- Requirements Recovery
- Traceability Generation
- CASE Environment Evolution
- Documentation Synchronization
- Digital Engineering
- Model-Based Engineering
- Critical-System Modernization

---

# Evidence Over Claims

The purpose of this repository is not to ask readers to accept claims.

The purpose is to publish representative artifacts, methodologies, and outputs that can be independently examined and evaluated.

Engineering credibility is established through observable results, traceability, reproducibility, and transparency.

Evidence matters more than claims.

Readers are encouraged to inspect the published artifacts and draw their own conclusions.

---

# Contact

If you are responsible for understanding, modernizing, certifying, securing, or sustaining a legacy software system, I would be interested in discussing your use case.

**Steve Whiseant**  
Email: [Steve.whiseant@gmail.com](mailto:Steve.whiseant@gmail.com)

Knowledge Discovery System

---

# License

See LICENSE.md for licensing information.
