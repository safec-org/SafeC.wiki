# 표준 라이브러리와 활용 분야

[홈](Home-ko) · [English](Standard-Library-and-Use-Cases) · [라이브러리 목록](https://safec-org.github.io/safec-docs/stdlib/)

SafeC는 시스템 프로그래밍을 기반으로 커널·펌웨어 외의 다양한 소프트웨어도 개발할 수 있도록 라이브러리를 확장하고 있습니다.

| 분야 | 문서화된 기능 | 레퍼런스 |
| --- | --- | --- |
| 데스크톱 GUI | 윈도우, 벡터 렌더링, 텍스트, 위젯 | [GUI](https://safec-org.github.io/safec-docs/stdlib/gui.html) |
| 풀스택 웹 | HTTP, 라우팅, WebSocket, WebAssembly, DOM | [HTTP/Web](https://safec-org.github.io/safec-docs/stdlib/http.html) |
| 오디오·MIDI | 장치 인터페이스와 실시간 처리 | [Audio/MIDI](https://safec-org.github.io/safec-docs/stdlib/audio.html) |
| DSP·수치 계산 | FFT, 필터, 리샘플링, 컨볼루션 | [DSP](https://safec-org.github.io/safec-docs/stdlib/dsp.html) |
| 이미지·시각 처리 | 컨볼루션, SIMD 기반 기능 | [SIMD](https://safec-org.github.io/safec-docs/stdlib/simd.html) |
| 머신러닝 | 텐서, 자동미분, 모델, CPU/GPU 백엔드 | [ML](https://safec-org.github.io/safec-docs/stdlib/ml.html) |
| Bare-Metal | HAL, 인터럽트, 메모리 매핑 I/O | [HAL](https://safec-org.github.io/safec-docs/stdlib/hal.html) |

이 외에도 컬렉션, 직렬화, 네트워킹, 암호화, 동시성, 테스트 등이 포함됩니다. **모듈이 존재한다는 사실만으로 모든 플랫폼에서 프로덕션 수준임이 입증되는 것은 아닙니다.** 최신 코드·문서·테스트를 확인하세요.

ML 장치 백엔드에는 CUDA, ROCm, Metal, Vulkan, WebGPU 경로가 포함됩니다. 이것이 SafeC 컴파일러가 Metal Shader 바이너리를 직접 생성한다는 의미는 아닙니다.

[예제 프로젝트](https://github.com/safec-org/SafeC/tree/main/examples)를 참고하세요.
