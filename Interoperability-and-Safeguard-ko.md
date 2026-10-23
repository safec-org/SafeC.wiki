# 상호운용성과 Safeguard

[홈](Home-ko) · [English](Interoperability-and-Safeguard) · [Safeguard 문서](https://safec-org.github.io/safec-docs/advanced/safeguard.html)

## 기존 코드베이스 통합

SafeC는 C 헤더·라이브러리를 포함한 **네이티브 C ABI 상호운용성**을 지향합니다. **Safeguard** 빌드·패키지 도구로 **SafeC, C, C++, Objective-C, Objective-C++** 파일을 함께 컴파일·링크하고 CMake 기반 의존성도 활용할 수 있습니다.

이는 혼합 언어 빌드와 C 호환 인터페이스를 의미합니다. SafeC가 임의의 C++ 템플릿이나 Objective-C 객체 코드를 SafeC 소스로 직접 해석한다는 뜻은 아닙니다. 필요한 경우 C ABI 래퍼를 사용합니다.

[C 상호운용성 문서](https://safec-org.github.io/safec-docs/reference/ffi.html)

## Safeguard 기본 명령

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

의존성 관리와 플랫폼별 앱 패키징도 지원합니다. 최신 Manifest 문법, CMake 연동, 플랫폼 지원 범위는 [공식 문서](https://safec-org.github.io/safec-docs/advanced/safeguard.html)를 확인하세요.

**도입 방향:** 기존 C 계열 구성요소는 유지하면서 안전성 검사가 도움이 되는 영역부터 SafeC를 점진적으로 적용합니다.
