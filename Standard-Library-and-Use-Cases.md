# Standard Library and Use Cases

[Home](Home) · [한국어](Standard-Library-and-Use-Cases-ko) · [Library index](https://safec-org.github.io/safec-docs/stdlib/)

SafeC is a systems language with libraries for a broad range of software, not only kernels and embedded firmware.

| Area | Documented examples | Reference |
| --- | --- | --- |
| Desktop GUI | Windowing, vector rendering, text and widgets | [GUI](https://safec-org.github.io/safec-docs/stdlib/gui.html) |
| Full-stack web | HTTP, routing, WebSockets, WebAssembly and DOM | [HTTP/Web](https://safec-org.github.io/safec-docs/stdlib/http.html) |
| Audio and MIDI | Device interfaces and real-time processing | [Audio/MIDI](https://safec-org.github.io/safec-docs/stdlib/audio.html) |
| DSP / numerics | FFT, filters, resampling and convolution | [DSP](https://safec-org.github.io/safec-docs/stdlib/dsp.html) |
| Visual processing | Convolution and SIMD building blocks | [SIMD](https://safec-org.github.io/safec-docs/stdlib/simd.html) |
| Machine learning | Tensors, autodiff, models, CPU/GPU backends | [ML](https://safec-org.github.io/safec-docs/stdlib/ml.html) |
| Bare metal | HAL, interrupts and memory-mapped I/O | [HAL](https://safec-org.github.io/safec-docs/stdlib/hal.html) |

Other modules cover containers, serialization, networking, cryptography, concurrency, testing and more. Available functionality and platform support must be checked against current source, documentation and tests; **module existence does not by itself establish production readiness**.

ML device backends include CUDA, ROCm, Metal, Vulkan and WebGPU paths. This does not mean the SafeC compiler directly emits native Metal shader binaries.

Explore the [example projects](https://github.com/safec-org/SafeC/tree/main/examples).
