# AI 코딩 에이전트 행동 예측 · 설계와 검증

## 데이터 구조

에이전트 이력 → 모델별 출력 → 14개 도구 중 예측. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["에이전트 이력"] --> N1["모델별 출력"] --> N2["14개 도구 중 예측"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["대화 기록"] --> N1["모델별 예측"] --> N2["결합"] --> N3["도구 선택"]
```

세 모델의 저장 정밀도를 달리해 패키지를 구성하고, 로드할 때 가중치를 복원합니다. 최종 파이프라인이 모델별 출력을 결합해 다음 도구를 선택합니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 기여 분담 | [CONTRIBUTIONS.md](https://github.com/jinsan02/2026-ai-sw-digital-competition-ai-track/blob/175a0fe964630cac40ad9f401d2526dac97ed3d0/CONTRIBUTIONS.md) |
| 학습 단계 | [docs/img/training_pipeline.svg](https://github.com/jinsan02/2026-ai-sw-digital-competition-ai-track/blob/175a0fe964630cac40ad9f401d2526dac97ed3d0/docs/img/training_pipeline.svg) |
| 추론 구성 | [docs/img/inference_architecture.svg](https://github.com/jinsan02/2026-ai-sw-digital-competition-ai-track/blob/175a0fe964630cac40ad9f401d2526dac97ed3d0/docs/img/inference_architecture.svg) |

## 검증 결과와 범위

예선 8위로 본선 진출, 최종 9위/269팀·AI부문 후원기업상. 팀원의 INT8 초안을 보조 모델용 INT4 저장 코덱으로 확장했습니다.

[기존 상세 문서](https://github.com/jinsan02/2026-ai-sw-digital-competition-ai-track/blob/175a0fe964630cac40ad9f401d2526dac97ed3d0/README.md)

## 결과를 다시 확인하는 방법

원래 가중치와 복원된 가중치의 출력, 패키지 용량, 평가 서버의 추론 제한을 함께 확인합니다. 제외된 데이터·가중치가 필요한 최종 점수 재현과 소스 검토를 분리합니다.
