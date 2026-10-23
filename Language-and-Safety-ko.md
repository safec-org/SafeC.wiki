# 언어와 안전성

[홈](Home-ko) · [English](Language-and-Safety) · [언어 레퍼런스](https://safec-org.github.io/safec-docs/reference/types.html)

## C 호환성과 현대적인 기능

SafeC는 C 스타일 개발에 **제네릭, 구조체 메서드, Slice, Optional, 패턴 매칭, defer, 타입이 있는 채널**과 컴파일 타임 기능을 추가합니다. `consteval`, `const fn`, `constinit`, `if const`, `static_assert` 등의 기능이 문서화되어 있습니다.

## 리전 기반 메모리 모델

`stack`, `heap`, `arena<R>`, `static` 리전을 구별하며, 컴파일러가 수명·이스케이프와 가변/공유 참조에 대한 제약을 검사합니다.

```c
region AudioPool { capacity: 65536 }
int x = 42;
&stack int ref = &x;
```

자세한 규칙은 [메모리와 리전](https://safec-org.github.io/safec-docs/reference/memory.html)을 참고하세요.

## 안전성의 범위와 한계

- 명시적 `unsafe` 블록과 외부 라이브러리 호출의 안전성에는 개발자 책임이 따릅니다.
- 컴파일 타임에 증명할 수 없는 인덱스 범위 등은 런타임 검사 대상이 될 수 있습니다.
- 일부 할당자 오류는 컴파일 타임이 아닌 런타임에서만 감지되며, 메모리 누수 부재가 일반적으로 증명되는 것은 아닙니다.
- C ABI 호환성이나 C 문법 수용만으로 타사 C/C++ 코드의 안전성이 입증되는 것은 아닙니다.

[안전성](https://safec-org.github.io/safec-docs/reference/safety.html), [C 상위 집합](https://safec-org.github.io/safec-docs/reference/c-superset.html), [컴파일 타임 인트로스펙션](https://safec-org.github.io/safec-docs/advanced/compile-time-introspection.html).
