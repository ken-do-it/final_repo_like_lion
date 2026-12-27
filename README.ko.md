# TripKo · 여행 쇼츠 번역

[English](./README.md) · [이기진](https://github.com/ken-do-it) · [프로젝트 사례](https://kenjustdoit.com/#/project/tripko) · [이력서](https://kenjustdoit.com/#/resume) · [kenjustdoitkr@gmail.com](mailto:kenjustdoitkr@gmail.com)

**6인 팀 · 2025.12–2026.01 · 쇼츠 API와 번역 서비스 개발, React 연동**  
Django · FastAPI · PostgreSQL · React

처음 영상을 조회하면 저장된 번역이 없고, 원문을 편집한 뒤에는 예전 번역이 남을 수 있습니다. 팀 프로젝트에서 제가 맡은 두 가지 문제입니다.

## 내가 맡은 부분

[캐시 검사](https://github.com/ken-do-it/final_repo_like_lion/blob/main/django_app/contents/services/translation_service.py#L329-L361) · [번역 캐시 무효화 · 87d091f](https://github.com/ken-do-it/final_repo_like_lion/commit/87d091fde5614dc6032d7f9137e27a279a209e75)

같은 영상의 설명이 바뀌어도 이전 번역이 남을 수 있어, 원문 해시나 원문 언어가 달라지면 저장된 번역을 폐기하고 다시 요청하도록 했습니다.

[번역 배치 처리](https://github.com/ken-do-it/final_repo_like_lion/blob/main/django_app/contents/services/translation_service.py#L377-L415) · [배치 병렬 처리 · 821d374](https://github.com/ken-do-it/final_repo_like_lion/commit/821d374eebe445ab0429b71cd24559ac9cde2f82)

배치 안의 텍스트 수를 제한하고 네트워크 대기를 겹치도록 1월 21일에 병렬 처리를 추가했습니다. 1월 8일 측정 이후의 변경입니다.

## 실측 기록과 해석 범위

2026년 1월 8일 Chrome 개발자 도구의 네트워크 탭에서 응답 시간을 확인해 PR #40에 기록했습니다. 매번 기존 번역을 지우고 쇼츠 목록을 일본어로 처음 요청했습니다. 순차 처리(batch=false)는 22.57초, 배치 처리(batch=true)는 2.22초였습니다.

[측정 기록 · PR #40](https://github.com/W-A-S-A-N-S/final_repo/pull/40) · [초기 배치 처리 · 9717766](https://github.com/ken-do-it/final_repo_like_lion/commit/9717766a3af24dc84b1b2bdece1d416583bf5398) · [비교 옵션 · 890b71c](https://github.com/ken-do-it/final_repo_like_lion/commit/890b71c002b73c136205fcd15622b5ead153f0d1) · [당시 Django 코드](https://github.com/W-A-S-A-N-S/final_repo/blob/d1d96dc1a4b8db03d8d7b14e030245e8f036a18a/django_app/contents/views.py#L601-L614)

각 방식의 기록값은 하나씩입니다. 반복 횟수와 실제 영상 수는 PR에 없어 평균을 산출할 수 없습니다. 목록 API 응답 시간이며 번역 모델만의 처리 시간이나 전체 페이지 로딩 시간은 아닙니다.

## 원문 언어별로 묶은 이유

첫 조회에는 재사용할 번역이 없어 캐시만으로는 대기 시간을 줄이기 어려웠습니다. 브라우저에서 개별 요청을 동시에 보내도 호출 수는 그대로입니다. FastAPI가 한 번에 원문 언어 하나를 받기 때문에 Django에서 같은 언어의 제목과 본문을 모아 보냈습니다.

1월 21일에는 텍스트를 최대 15개씩 나눠 목록 요청 하나당 최대 5개 스레드로 처리했습니다. 묶음 크기와 동시 요청 수를 제한하면서 대기 시간을 겹칠 수 있지만, 여러 사용자가 동시에 요청하면 외부 API 부하는 늘 수 있습니다. 1월 8일 수치로 이 변경의 효과나 설정의 최적 여부를 판단할 수는 없습니다.

Django에서 묶음 호출 중 예외를 잡으면 해당 묶음은 원문으로 표시하고 캐시에 쓰지 않습니다. 번역 서비스가 원문을 정상 응답으로 돌려주면 이 예외 처리는 적용되지 않습니다.

[배치 예외 처리](./django_app/contents/services/translation_service.py#L379-L414) · [어댑터의 원문 반환](./fastapi_ai_translation/translation/openai_adapter.py#L85-L105)

[FastAPI 일괄 번역](https://github.com/ken-do-it/final_repo_like_lion/blob/main/fastapi_ai_translation/translation/router.py#L96-L123) · [Docker Compose](https://github.com/ken-do-it/final_repo_like_lion/blob/main/docker-compose.yaml)

## 개발 환경

[설치 및 기술 문서](./PROJECT-GUIDE.md) · 코드 검토에는 로컬 실행이 필요하지 않습니다.

별도 개발 환경에서 문서에 따라 설정을 마친 뒤 사용할 명령입니다. **docker compose up -d --build**
