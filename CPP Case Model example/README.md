# C++ Case Model Example -- VendorAdmin (Qt/C++)

This folder contains a complete Data Flow Diagram reconstructed by KDS from a real Qt/C++ desktop application (`VendorAdmin`), published one page per file (`Page_1.pdf` through `Page_74.pdf`).

## Why this example matters

Every other model published in this repository -- including the 3,883-page DFD in `3880 Page DFD ARM64 ASM` -- was reconstructed from ARM64 assembly. This example is reconstructed from a different language entirely: modern C++ (Qt widgets, JSON, networking, and third-party libraries like bcrypt), parsed directly from source rather than disassembled.

KDS's reconstruction and optimization engine -- the backend that resolves aliases, consolidates duplicate call sites, and lays out the final hierarchy -- is exactly the same engine used for the ARM64 model. The only new component is the frontend: a new source-language parser (UniversalCppParser, built on Clang/libTooling) that walks a C++ translation unit and emits the same intermediate call-graph format the backend already consumes. Everything downstream -- consolidation, Level-0 promotion of external interfaces, pagination, hyperlinked navigation -- is unchanged.

In other words: this isn't a theoretical claim that KDS "could" support other languages. It's a second, working frontend, pointed at a real codebase, producing a real model through the same pipeline.

## What's modeled

`VendorAdmin` is a Qt-based desktop admin application: login and password-change flows, JSON-backed configuration and job-ticket data, a message/mailbox viewer, file-system and network operations, and the usual Qt widget/dialog machinery.

## Statistics

- **Source**: VendorAdmin, a Qt/C++ desktop application

- **Entities extracted**: 812 total -- 115 processes, 517 datastores, 180 external interfaces (Qt, STL, and third-party library calls, consistently surfaced at Level-0 per the same structured-analysis convention used throughout KDS)

- **Pages**: 74

- Generated with UniversalCppParser (new C++ frontend, Clang/libTooling-based) feeding the same Case Structural Determination Tool (Optomizer) and Case Migration backend used for the ARM64 assembly model

## Navigating this folder on GitHub

Each page carries internal navigation links to related pages, generated as part of the reconstruction, the same as the ARM64 model. To view a specific page directly:

```
https://github.com/KnowledgeDiscoverySystem/Knowledge-Discovery-System/blob/main/CPP%20Case%20Model%20example/Page_1.pdf
```

## Viewing

- **Online:** open [Page 1](https://knowledgediscoverysystem.github.io/Knowledge-Discovery-System/CPP%20Case%20Model%20example/Page_1.pdf) and click through in your browser.
- **Offline:** download [cpp-case-model.zip](https://github.com/KnowledgeDiscoverySystem/Knowledge-Discovery-System/releases/latest/download/cpp-case-model.zip), unzip it, and open `Page_1.pdf` in Adobe Acrobat Reader. The PDFs stored in this repository use web links.
- [How to navigate](https://knowledgediscoverysystem.github.io/Knowledge-Discovery-System/cpp-case-model-vendoradmin.html#navigate)
