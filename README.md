# TripKo · Translation for short travel videos

[한국어](./README.ko.md) · [Kijin Lee](https://github.com/ken-do-it) · [Case study](https://kenjustdoit.com/en/#/project/tripko) · [Resume](https://kenjustdoit.com/en/#/resume) · [kenjustdoitkr@gmail.com](mailto:kenjustdoitkr@gmail.com)

**Team of six · Dec 2025–Jan 2026 · Built the video API and translation service and integrated both with React**  
Django · FastAPI · PostgreSQL · React

The first request had no cached translations to reuse. Later, edits could leave stale translations in the cache. I worked on both problems in this team repository.

## My contribution

[Cache lookup](https://github.com/ken-do-it/final_repo_like_lion/blob/main/django_app/contents/services/translation_service.py#L329-L361) · [Cache invalidation · 87d091f](https://github.com/ken-do-it/final_repo_like_lion/commit/87d091fde5614dc6032d7f9137e27a279a209e75)

To avoid serving stale translations after an edit, I invalidated cached translations when the source text hash or detected language changed.

[Batch translation](https://github.com/ken-do-it/final_repo_like_lion/blob/main/django_app/contents/services/translation_service.py#L377-L415) · [Parallel batches · 821d374](https://github.com/ken-do-it/final_repo_like_lion/commit/821d374eebe445ab0429b71cd24559ac9cde2f82)

On 21 January, I added bounded parallelism to overlap network waits. The 8 January comparison predates this change.

## What the timings show

On 8 January 2026, I recorded the first video list request in Japanese in PR #40. I cleared saved translations before each run. Chrome DevTools showed 22.57 s for sequential calls (batch=false) and 2.22 s for batching (batch=true).

[Timings · PR #40](https://github.com/W-A-S-A-N-S/final_repo/pull/40) · [Initial batching · 9717766](https://github.com/ken-do-it/final_repo_like_lion/commit/9717766a3af24dc84b1b2bdece1d416583bf5398) · [Mode switch · 890b71c](https://github.com/ken-do-it/final_repo_like_lion/commit/890b71c002b73c136205fcd15622b5ead153f0d1) · [Django at the time](https://github.com/W-A-S-A-N-S/final_repo/blob/d1d96dc1a4b8db03d8d7b14e030245e8f036a18a/django_app/contents/views.py#L601-L614)

The PR reports one time per mode and gives no repeat count or video count. These are list API response times, not averages, model-only timings or full page loads.

## Why group by language?

A cache cannot help with text that has never been translated. Sending individual calls in parallel from the browser would still leave the same number of requests. Because FastAPI accepts one source language per batch, I grouped titles and descriptions by language in Django.

On 21 January, I split larger groups into batches of up to 15 texts and used up to five threads per list request. This overlaps network waits while limiting concurrency within each request. Concurrent users can still increase the load on the translation service. The earlier timings do not establish the effect of this change or whether these limits are optimal.

If Django catches a batch exception, it displays the original text and skips the cache write for that batch. This safeguard does not cover a successful response containing the original text.

[Batch exception handling](./django_app/contents/services/translation_service.py#L379-L414) · [Adapter fallback](./fastapi_ai_translation/translation/openai_adapter.py#L85-L105)

[FastAPI batch endpoint](https://github.com/ken-do-it/final_repo_like_lion/blob/main/fastapi_ai_translation/translation/router.py#L96-L123) · [Docker Compose](https://github.com/ken-do-it/final_repo_like_lion/blob/main/docker-compose.yaml)

## Local development

[Setup and technical guide (한국어)](./PROJECT-GUIDE.md) · You can review the linked code without running the project.

Once the development environment is configured as described in the guide, run the following commands in order. **docker compose up -d --build**
