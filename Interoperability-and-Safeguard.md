# Interoperability and Safeguard

[Home](Home) · [한국어](Interoperability-and-Safeguard-ko) · [Safeguard documentation](https://safec-org.github.io/safec-docs/advanced/safeguard.html)

## Work with existing codebases

SafeC is designed for **native C ABI interoperability**, including C headers and libraries. Its **Safeguard** package/build tool supports compiling and linking mixed **SafeC, C, C++, Objective-C and Objective-C++** sources and using CMake-based dependencies.

This means mixed-language builds and C-compatible interfaces; it does **not** mean SafeC itself parses arbitrary C++ templates or Objective-C object code as SafeC source. Use a C ABI wrapper for language-specific APIs when needed.

[C interoperability reference](https://safec-org.github.io/safec-docs/reference/ffi.html)

## Typical Safeguard commands

```bash
safeguard new hello
cd hello
safeguard build
safeguard run
safeguard check
safeguard test
safeguard lint
safeguard format
```

Safeguard also manages dependencies and supports platform-specific application bundling. Check the official [package-manager guide](https://safec-org.github.io/safec-docs/advanced/safeguard.html) for the current manifest syntax, CMake integration, and supported platforms.

**Migration principle:** keep working C-family components and introduce SafeC incrementally where its safety checks provide value.
