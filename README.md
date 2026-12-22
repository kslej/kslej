# 노대철 · Dae-Cheol Noh

ML Engineer at [Nota AI](https://www.nota.ai) · [기술 블로그](https://bolero2.github.io/) · [프로필과 논문](https://bolero2.github.io/profile/) · [연락하기](mailto:sheocjf1025@gmail.com)

Computer Vision 모델을 학습시키고, 모델을 실제로 사용하기까지 필요한 도구를 개발합니다. 요즘은 같은 모델이 어떤 이미지에서는 잘 동작하고 어떤 이미지에서는 틀리는 이유를 어떻게 확인할 수 있을지 공부하고 있습니다.

## Projects

| 프로젝트 | 어떤 걸 만들었나 |
| --- | --- |
| [Agent Project Kit](https://github.com/bolero2/agent-project-kit) | Claude Code와 Codex 간 작업 인수인계와 프로젝트별 Skill 관리 |
| [ClaudeDeck](https://github.com/bolero2/ClaudeDeck) | 여러 Claude Code 세션을 확인할 수 있는 macOS 메뉴 막대 앱 |
| [Model Atlas](https://github.com/bolero2/model-atlas) | 모델과 데이터의 관계를 시각화하는 XAI 실험 도구 |
| [PIDNet](https://github.com/bolero2/PIDNet-tf2) · [DeepLab V3](https://github.com/bolero2/deeplab-v3-torch) | TensorFlow와 PyTorch로 구현한 Semantic Segmentation 모델 |
| [Object Detection Metric](https://github.com/bolero2/object-detection-metric-dc) | CSV 형식의 검출 결과로 mAP 계산 |
| [Regression Statistics](https://github.com/bolero2/Regression-statistics) | 선형 회귀의 통계량 계산 및 statsmodels와 비교 |

[개인 프로젝트 더 보기 →](https://bolero2.github.io/projects/) · 일부 저장소는 열람 권한이 필요합니다.

## Open Source

[RustFS](https://github.com/rustfs/rustfs)에 기여한 두 PR이 병합됐습니다. [개발 기록](https://bolero2.github.io/posts/rustfs-ftps-amqp/)

- [#8064](https://github.com/rustfs/rustfs/pull/8064) · FTPS 파일 업로드를 Multipart Streaming으로 변경
- [#8066](https://github.com/rustfs/rustfs/pull/8066) · AMQP 알림의 Records에 S3 Event를 직접 전달하도록 수정

## Writing

- [Model Atlas 개발 기록 — 오분류 이미지와 임베딩 시각화](https://bolero2.github.io/posts/model-atlas-errors/)
- [pg_lake 이관 전후 데이터 비교와 목록 조회 쿼리 검증](https://bolero2.github.io/posts/pg-lake-validation/)
- [MinIO에서 RustFS로 전환할 때 S3 API 동작 확인하기](https://bolero2.github.io/posts/rustfs-s3/)
- [Claude Code와 Playwright를 이용한 QA 재현 및 검증](https://bolero2.github.io/posts/playwright-qa/)
- [HANDOFF.md를 활용한 Claude Code와 Codex 간 작업 인계](https://bolero2.github.io/posts/handoff/)
- [에이전트 훅에서 git -C 옵션에 따른 커밋 대상 저장소 판별](https://bolero2.github.io/posts/git-directory/)
- [API 타임아웃 후 재시도 시 멱등성 키로 중복 저장 방지](https://bolero2.github.io/posts/retry/)
- [온프레미스 GPU 서버에 Kubernetes와 Kubeflow Pipelines 설치하기](https://bolero2.github.io/posts/kubeflow-gpu/)
- [Scikit Learn 모델에서 std. error, t-value, p-value 구하기](https://bolero2.github.io/posts/regression-statistics/)

[전체 글 →](https://bolero2.github.io/) · [RSS](https://bolero2.github.io/feed.xml)

## Research

손 제스처 인식과 손끝 탐지를 연구했습니다. 이후에는 내시경 영상의 병변 검출과 분류, 온디바이스 세포 검출 및 계수 프로젝트에 참여했습니다.

[논문 4편과 KSC 2018 수상 기록 →](https://bolero2.github.io/profile/)
