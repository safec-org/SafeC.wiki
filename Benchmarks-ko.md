# 벤치마크

[홈](Home-ko) · [English](Benchmarks) · **[공식 벤치마크 및 측정 방법](https://safec-org.github.io/safec-docs/benchmarks.html)**

SafeC 프로젝트는 CPU/GPU 기반 시스템·서버·DSP·머신러닝 학습 및 추론 벤치마크를 공개하고 있습니다.

## 결과 해석 시 유의사항

- 수치는 **프로젝트 자체 보고값**이며 독립 인증 결과가 아닙니다.
- CPU/GPU, 버전, 최적화 옵션, 정밀도, 배치 크기, 알고리즘 등을 함께 비교해야 합니다.
- Arena 할당과 일반적인 객체별 할당은 **메모리 전략이 다르므로** 보편적인 언어 성능 차이로 해석해서는 안 됩니다.
- 작은 ML 테스트는 프레임워크와 커널 실행 오버헤드의 영향을 많이 받을 수 있습니다.
- 일부 설정에서는 PyTorch·MLX가 더 빠른 결과를 보이므로 모든 작업에서 SafeC가 우세한 것은 아닙니다.

공개 보고서에는 C에 가까운 재귀 Fibonacci, 리전 기반 Binary Trees, NVIDIA H200·AMD MI100·Apple M1 Pro의 ML 측정이 포함됩니다. 최신 수치와 소스, 측정 한계는 **공식 보고서**에서 확인하세요.

## 재현 확인 항목

1. 하드웨어·OS·컴파일러/프레임워크 버전·데이터·정밀도·최적화 옵션 기록
2. 재현 가능한 소스와 실행 명령 공유
3. 가능한 경우 동일한 메모리 전략과 수학적 계산 비교
4. 위키 수정 제안에는 PR과 원시 측정 결과 연결

[저장소](https://github.com/safec-org/SafeC) · [이슈](https://github.com/safec-org/SafeC/issues)
