# SafeC 위키

**C의 성능에 컴파일 타임 안전성을 더하다.**

SafeC는 리전 기반 메모리 모델, 컴파일 타임 검사, **C ABI 호환성**, 명시적인 자원 제어를 결합한 오픈소스 시스템 프로그래밍 언어입니다.

SafeC는 시스템 프로그래밍을 넘어 데스크톱 GUI, 풀스택 웹, 오디오/MIDI·디지털 신호처리, 이미지 처리, 머신러닝, 임베디드 및 Bare-Metal 개발을 지원하는 생태계를 구축하고 있습니다. 각 모듈의 구현·지원 수준과 성숙도는 다를 수 있습니다.

**[English](Home) · [공식 문서](https://safec-org.github.io/safec-docs/ko/) · [GitHub](https://github.com/safec-org/SafeC) · [후원](https://github.com/sponsors/safec-org)**

## 문서 안내

- [시작하기](Getting-Started-ko) — 설치, 프로젝트 생성, 개발 환경
- [언어와 안전성](Language-and-Safety-ko) — 리전, 컴파일 타임 계산, unsafe 영역
- [상호운용성과 Safeguard](Interoperability-and-Safeguard-ko) — 기존 C, C++, Objective-C 코드 활용
- [표준 라이브러리와 활용 분야](Standard-Library-and-Use-Cases-ko) — 웹, GUI, DSP, ML, 임베디드
- [벤치마크](Benchmarks-ko) — 측정 방법, 주의점, 재현
- [기여 및 후원](Contributing-and-Sponsorship-ko)
- [주간 변경사항](Weekly-Changes-ko)

## 핵심 특징

| 구분 | 특징 |
| --- | --- |
| 메모리 안전성 | 리전 기반 참조, 수명·이스케이프·차용 검사 |
| 저수준 제어 | 명시적 메모리 관리와 제한된 unsafe 탈출구 |
| 호환성 | C ABI 및 C 계열 라이브러리 통합 |
| 현대적 문법 | 제네릭, 슬라이스, Optional, 패턴 매칭, 컴파일 타임 평가 |
| 개발 환경 | LLVM 컴파일러, **Safeguard**, 언어 서버 |
| 라이선스 | MIT |

**주의:** C 상위 집합을 지향한다는 사실이 임의의 모든 C 프로그램에 자동 안전성 보장을 제공한다는 의미는 아닙니다. Unsafe 연산과 외부 코드의 위험성은 별도로 관리해야 합니다. [C 호환성](https://safec-org.github.io/safec-docs/reference/c-superset.html), [안전성](https://safec-org.github.io/safec-docs/reference/safety.html) 문서를 참고하세요.

이 위키는 요약 가이드이며, 기술적 세부사항은 [공식 문서](https://safec-org.github.io/safec-docs/ko/)와 [소스 저장소](https://github.com/safec-org/SafeC)가 기준입니다.
