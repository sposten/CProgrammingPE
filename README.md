# CProgrammingPE — The "Pro Enough" Guide to C

A friendly, practical, zero-gatekeeping guide to C for students and new engineers: from "how does a `.c` file become a program?" to a multi-file, tested, sanitizer-clean project.

## Files in This Repository

- **[`pro-enough-c-guide.md`](pro-enough-c-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, code and exercises).
- **[`pro-enough-c-guide.html`](pro-enough-c-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-c-guide.pdf`](pro-enough-c-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: The Foundations** — Why C still matters (kernels, embedded, databases, runtimes, the C ABI), the 90-second history from BCPL and B to C23, toolchains (GCC, Clang, MSVC, Xcode CLT), the preprocess/compile/assemble/link pipeline with `-E`/`-S`/`-c`, and warning flags.
2. **Part 2: The Core Mental Models** — Types and `<stdint.h>`, signed/unsigned pitfalls and integer promotion, operators and control flow, functions and the stack, pointers explained with pictures, array decay, strings (and why `gets`/`strcpy` are dangerous), `malloc`/`free` and ownership, structs/unions/enums/`typedef`, bitwise operations and bit fields, `const` and `volatile`.
3. **Part 3: The Everyday Toolbelt** — The preprocessor, multi-file programs and `static`/`extern` linkage, `make`/CMake/Meson, a standard library tour, file I/O, function pointers and `qsort`, debugging with `lldb`/`gdb`.
4. **Part 4: Hands-On (Sections 23–29)** — Build `kvs`, a small persistent key-value store with a hash table, across several files with a Makefile, unit tests, ASan/UBSan, leak checks and static analysis.
5. **Part 5: C in the Real World** — Undefined behavior with real examples, POSIX system programming (files, `fork`/`exec`, pipes, signals), sockets, C23 highlights, writing secure C (CERT C, hardening flags, `-fbounds-safety`), FFI from Python and Rust, and embedded C.
6. **Part 6: When Things Go Wrong** — A playbook for segfaults, linker errors, garbage output, leaks and works-in-debug-not-in-release bugs.
7. **Appendix A:** The "Pro Enough" C Cheat Sheet.
8. **Appendix B:** A–Z Glossary.
9. **Appendix C:** Where to Learn More (books, references, communities, practice).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-c-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/CProgrammingPE/pro-enough-c-guide.md
```

Writes the `.html` and `.pdf` next to the `.md`.

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
