# TripKo · 여행 쇼츠 번역

[English](./README.md) · [이기진](https://github.com/ken-do-it) · [프로젝트 사례](https://kenjustdoit.com/#/project/tripko) · [이력서](https://kenjustdoit.com/#/resume) · [kenjustdoitkr@gmail.com](mailto:kenjustdoitkr@gmail.com)

**6인 팀 · 2025.12–2026.01 · 쇼츠 API와 번역 서비스 개발, React 연동**  
Django · FastAPI · PostgreSQL · React

처음 영상을 조회하면 저장된 번역이 없고, 원문을 편집한 뒤에는 예전 번역이 남을 수 있습니다. 팀 프로젝트에서 제가 맡은 두 가지 문제입니다.

## 내가 맡은 부분

[캐시 검사](https://github.com/ken-do-it/final_repo_like_lion/blob/main/django_app/contents/services/translation_service.py#L329-L361) · [번역 캐시 무효화 · 87d091f](https://github.com/ken-do-it/final_repo_like_lion/commit/87d091fde5614dc6032d7f9137e27a279a209e75)

같은 영상의 설명이 바뀌어도 이전 번역이 남을 수 있어, 원문 해시나 원문 언어가 달라지면 저장된 번역을 폐기하고 다시 요청하도록 했습니다.

[번역 배치 처리](https://github.com/ken-do-it/final_repo_like_lion/blob/main/django_app/contents/services/translation_service.py#L377-L415) · [배치 병렬 처리 · 821d374](https://github.com/ken-do-it/final_repo_like_lion/commit/821d374eebe445ab0429b71cd24559ac9cde2f82)

첫 요청에서는 캐시를 쓸 수 없어 언어별 요청을 최대 15개씩 나눠 최대 5개 작업으로 병렬 처리했습니다. 기존의 원문 대체와 실패 결과 저장 방지 동작은 유지했습니다.

**팀 내부 측정 · 22.57초 → 2.22초**

캐시가 비어 있을 때 쇼츠 목록의 제목·설명·장소를 처음 일본어로 번역하는 단계만 측정했습니다. 전체 페이지 로딩 시간과 사용자 평균은 측정하지 않았습니다.

[FastAPI 일괄 번역](https://github.com/ken-do-it/final_repo_like_lion/blob/main/fastapi_ai_translation/translation/router.py#L96-L123) · [Docker Compose](https://github.com/ken-do-it/final_repo_like_lion/blob/main/docker-compose.yaml)

## 개발 환경

[설치 및 기술 문서](./PROJECT-GUIDE.md) · 코드 검토에는 로컬 실행이 필요하지 않습니다.

별도 개발 환경에서 문서에 따라 설정을 마친 뒤 사용할 명령입니다. **docker compose up -d --build**
