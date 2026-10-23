# SafeC Wiki

**The Performance of C. The Safety C Deserves.**

SafeC is a region-aware, compile-time-first systems programming language that extends C-style programming with modern features, native **C ABI compatibility**, and explicit control over resources.

SafeC is built for systems programming **and beyond**: desktop GUI applications, full-stack web development, audio/MIDI and digital signal processing, image processing, machine learning, and embedded/bare-metal applications. Capability availability and maturity can vary by module and target.

**[한국어](Home-ko) · [Documentation](https://safec-org.github.io/safec-docs/) · [GitHub](https://github.com/safec-org/SafeC) · [Sponsor](https://github.com/sponsors/safec-org)**

## Wiki contents

- [Getting Started](Getting-Started) — installation, first project, toolchain
- [Language and Safety](Language-and-Safety) — regions, compile-time evaluation, safe/unsafe boundaries
- [Interoperability and Safeguard](Interoperability-and-Safeguard) — C, C++, Objective-C and project builds
- [Standard Library and Use Cases](Standard-Library-and-Use-Cases) — web, GUI, DSP, ML, embedded
- [Benchmarks](Benchmarks) — methodology, limitations, reproducibility
- [Contributing and Sponsorship](Contributing-and-Sponsorship)
- [Weekly Changes](Weekly-Changes)

## The project in brief

| Area | Core approach |
| --- | --- |
| Memory safety | Region-aware references, lifetime/escape and borrowing checks |
| Low-level control | Explicit memory management and bounded unsafe escape hatches |
| Compatibility | C ABI and integration with existing C-family libraries |
| Modern language | Generics, slices, optional types, pattern matching, compile-time evaluation |
| Toolchain | LLVM compiler, **Safeguard** build/package manager, language server |
| Open source | MIT License |

**Important:** A C-superset goal does not imply every arbitrary C program becomes statically safe. Unsafe operations, foreign calls and unproven behavior may require programmer review. See the [C compatibility](https://safec-org.github.io/safec-docs/reference/c-superset.html) and [safety](https://safec-org.github.io/safec-docs/reference/safety.html) documentation.

This wiki is a curated introduction. The [official docs](https://safec-org.github.io/safec-docs/) and [source repository](https://github.com/safec-org/SafeC) remain authoritative.