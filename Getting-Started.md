# Getting Started

[Home](Home) · [한국어](Getting-Started-ko) · [Official installation guide](https://safec-org.github.io/safec-docs/guide/getting-started.html)

## Requirements

The repository README specifies **Clang/LLVM 21+** for processing the emitted LLVM IR, plus platform-specific support for current prebuilt releases. See [Releases](https://github.com/safec-org/SafeC/releases) for the latest binaries and compatibility notes.

## Install

macOS / Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/safec-org/SafeC/main/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/safec-org/SafeC/main/install.ps1 | iex
```

Review remote install scripts before execution in sensitive environments. The installer supports custom prefixes and version pinning as documented in the README.

## Create and run a project

```bash
safeguard new hello
cd hello
safeguard run
```

A simple SafeC program (`src/main.sc`):

```c
extern int printf(const char* fmt, ...);
int main() {
    printf("Hello from SafeC!\n");
    return 0;
}
```

For tested examples involving regions, GUI and web applications see [examples](https://github.com/safec-org/SafeC/tree/main/examples) and the [SafeC book](https://safec-org.github.io/safec-docs/book/).

Next: [Language and Safety](Language-and-Safety), [Safeguard interoperability](Interoperability-and-Safeguard).
