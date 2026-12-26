# TripKo · Translation for short travel videos

[한국어](./README.ko.md) · [Kijin Lee](https://github.com/ken-do-it) · [Case study](https://kenjustdoit.com/en/#/project/tripko) · [Resume](https://kenjustdoit.com/en/#/resume) · [kenjustdoitkr@gmail.com](mailto:kenjustdoitkr@gmail.com)

**Team of six · Dec 2025–Jan 2026 · Built the video API and translation service and integrated both with React**  
Django · FastAPI · PostgreSQL · React

The first request had no cached translations to reuse. Later, edits could leave stale translations in the cache. I worked on both problems in this team repository.

## My contribution

[Cache lookup](https://github.com/ken-do-it/final_repo_like_lion/blob/main/django_app/contents/services/translation_service.py#L329-L361) · [Cache invalidation · 87d091f](https://github.com/ken-do-it/final_repo_like_lion/commit/87d091fde5614dc6032d7f9137e27a279a209e75)

To avoid serving stale translations after an edit, I invalidated cached translations when the source text hash or detected language changed.

[Batch translation](https://github.com/ken-do-it/final_repo_like_lion/blob/main/django_app/contents/services/translation_service.py#L377-L415) · [Parallel batches · 821d374](https://github.com/ken-do-it/final_repo_like_lion/commit/821d374eebe445ab0429b71cd24559ac9cde2f82)

A cold cache could not help the first request. I split each language group into batches of up to 15 texts and ran up to five workers, preserving the existing fallback that displays original text without caching it.

**Team benchmark · 22.57 s → 2.22 s**

The team timed only the first Japanese translation of video titles, descriptions and locations with an empty cache. The benchmark excludes page rendering and does not represent average user latency.

[FastAPI batch endpoint](https://github.com/ken-do-it/final_repo_like_lion/blob/main/fastapi_ai_translation/translation/router.py#L96-L123) · [Docker Compose](https://github.com/ken-do-it/final_repo_like_lion/blob/main/docker-compose.yaml)

## Local development

[Setup and technical guide (한국어)](./PROJECT-GUIDE.md) · You can review the linked code without running the project.

Once the development environment is configured as described in the guide, run the following commands in order. **docker compose up -d --build**
