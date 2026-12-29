# Awesome Assembly



[![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists) [![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) [![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) [![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) [![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) [![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) [![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists) [![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ)

## Table of Contents

- [Assemblers & Compilers](#assemblers-compilers)
- [Disassemblers & Reverse Engineering](#disassemblers-reverse-engineering)
- [Debuggers & Emulators](#debuggers-emulators)
- [Architectures & Instruction Sets](#architectures-instruction-sets)
  - [x86 & x86-64](#x86-x86-64)
  - [ARM & AArch64](#arm-aarch64)
  - [RISC-V](#risc-v)
- [Related Awesome Lists](#related-awesome-lists)
- [Contribute](#contribute)
- [License](#license)

> A curated list of resources for Assembly language, assemblers, disassemblers, reverse engineering frameworks, instruction set architectures (ISAs), and bare-metal systems programming.

Assembly language represents machine code instructions in human-readable mnemonic form. Providing direct hardware manipulation, fine-grained register management, and predictable memory timing, assembly powers bootloaders, operating system kernels, device drivers, embedded firmware, high-performance computing (HPC) primitives, and reverse engineering toolchains across x86-64, ARM, RISC-V, and legacy architectures. This list is intended for systems software engineers, reverse engineers, security researchers, compiler developers, and embedded firmware architects.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Assemblers & Compilers

Cross-platform assemblers, macro processors, and code generators translating assembly source files into binary machine code.

- [NASM (Netwide Assembler)](https://www.nasm.us/) — Popular open-source 80x86 and x86-64 assembler featuring portable syntax and multi-output format support (ELF, Mach-O, PE).
- [FASM (Flat Assembler)](https://flatassembler.net/) — Fast, self-hosting assembly language compiler for x86 and x86-64 architectures executing multiple optimization passes.
- [GNU Assembler (GAS)](https://www.gnu.org/software/binutils/) — Default assembler backend for the GNU Binutils project supporting AT&T and Intel syntax across diverse target architectures.
- [Yasm](https://yasm.tortall.net/) — Complete rewrite of NASM supporting x86 and AMD64 instruction sets under a BSD license.
- [MASM (Microsoft Macro Assembler)](https://learn.microsoft.com/en-us/cpp/assembler/masm/microsoft-macro-assembler-reference) — X86 and x64 assembler integrated into Visual Studio for Microsoft Windows build environments.
- [customasm](https://github.com/hlorenzi/customasm) — Configurable assembler written in Rust designed to construct machine code for custom user-defined CPU architectures.

## Disassemblers & Reverse Engineering

Binary analysis engines, decompiler frameworks, and program slicers converting raw byte streams back into assembly instructions.

- [Capstone](https://www.capstone-engine.org/) — Lightweight, multi-platform, multi-architecture disassembly framework supporting x86, ARM, MIPS, RISC-V, and PowerPC.
- [Ghidra](https://ghidra-sre.org/) — Software reverse engineering (SRE) suite developed by the NSA featuring a disassembler, decompiler, and scriptable analyzer.
- [Radare2](https://www.radare.org/) — Open-source command-line framework for binary analysis, disassembly, patch editing, and shellcode execution.
- [IDA Free](https://hex-rays.com/ida-free/) — Freeware version of the industry-standard disassembler for analyzing compiled Windows, Linux, and macOS binaries.
- [Plasma](https://github.com/joel225/plasma) — Interactive disassembler generating colorized pseudo-code for x86, ARM, and MIPS binaries.

## Debuggers & Emulators

Low-level dynamic analysis utilities, CPU simulators, and REPL environments for inspecting assembly registers and memory state.

- [x64dbg](https://x64dbg.com/) — Open-source x64 and x32 binary debugger for Windows featuring assembly-level execution tracing.
- [rappel](https://github.com/yrp604/rappel) — Linux-based interactive assembly REPL supporting x86, amd64, armv7, and armv8 instruction testing.
- [QEMU](https://www.qemu.org/) — Generic open-source machine emulator and virtualizer supporting hardware-assisted and full ISA emulation.
- [SASM](https://dman95.github.net/SASM/) — Cross-platform simple integrated development environment (IDE) for NASM, MASM, GAS, and FASM.

## Architectures & Instruction Sets

Reference guides, SIMD vector extensions, and hardware specifications for major CPU instruction set architectures.

### x86 & x86-64

- [Intel 64 and IA-32 Architectures Software Developer's Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Definitive multi-volume hardware reference for x86 execution environments, AVX-512 extensions, and system programming.
- [AMD64 Architecture Programmer's Manual](https://www.amd.com/en/developer/resources/developer-guides.html) — Technical manuals detailing AMD64 general-purpose, SSE, AVX, and system instructions.

### ARM & AArch64

- [ARM Architecture Reference Manual](https://developer.arm.com/documentation) — Core specification for ARMv8-A and ARMv9-A AArch64/AArch32 instruction sets and NEON SIMD vector extensions.
- [CMSIS (Common Microcontroller Software Interface Standard)](https://github.com/ARM-software/CMSIS_5) — Vendor-independent hardware abstraction layer for Arm Cortex-M processor microcontrollers.

### RISC-V

- [RISC-V ISA Specifications](https://riscv.org/technical/specifications/) — Open, royalty-free Instruction Set Architecture manuals covering base integer sets (RV32I/RV64I) and standard extensions.

## Related Awesome Lists

- [Awesome COBOL](https://github.com/brandonhimpfen/awesome-cobol) — Enterprise transaction engines, copybook parsers, and mainframe emulation suites.
- [Awesome D](https://github.com/brandonhimpfen/awesome-d) — High-performance systems languages, CTFE metaprogramming, and fiber concurrency.
- [Awesome Open Source](https://github.com/brandonhimpfen/awesome-open-source) — Guidelines, licensing models, and project governance for open software repositories.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
