# 시작하기

[홈](Home-ko) · [English](Getting-Started) · [공식 시작 가이드](https://safec-org.github.io/safec-docs/guide/getting-started.html)

## 준비 사항

저장소 README 기준으로 LLVM IR 처리에 **Clang/LLVM 21 이상**이 필요합니다. 운영체제 및 아키텍처별 배포 바이너리 지원은 [Releases](https://github.com/safec-org/SafeC/releases)에서 확인하세요.

## 설치

macOS / Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/safec-org/SafeC/main/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/safec-org/SafeC/main/install.ps1 | iex
```

보안이 중요한 환경에서는 원격 설치 스크립트를 실행하기 전에 내용을 확인하세요. 설치 경로 및 버전 지정 옵션은 README에 정리되어 있습니다.

## 프로젝트 생성 및 실행

```bash
safeguard new hello
cd hello
safeguard run
```

간단한 예제 (`src/main.sc`):

```c
extern int printf(const char* fmt, ...);
int main() {
    printf("Hello from SafeC!\n");
    return 0;
}
```

리전, GUI, 웹 관련 예제는 [저장소 예제](https://github.com/safec-org/SafeC/tree/main/examples)와 [SafeC 입문서](https://safec-org.github.io/safec-docs/book/)에서 확인하세요.

다음: [언어와 안전성](Language-and-Safety-ko), [Safeguard 및 상호운용성](Interoperability-and-Safeguard-ko).
