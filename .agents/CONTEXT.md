# ZANG — контекст проекта

Updated: 2026-11-28. Repository: nika96830-ui/zenk.

## Источники решений

- Основная ветка — `main`. На момент подготовки плана её коммит — `8d88a067402002a13808840707108c8daf5c3624`. Текущий кандидат приложения — [PR #28](https://github.com/nika96830-ui/zenk/pull/28). Результаты относятся к конкретным коммитам.
- Поведение интерфейса, авторизации и аудио определяют `src/App.tsx`, `src/pages/`, `src/services/` и `src/hooks/`. Приложение поддерживает AZ, EN, TR и RU.
- Контракты API и границы доступа определяют `supabase/functions/`, `supabase/config.toml`, версионированные миграции и SQL-проверки в `tests/sql/`. Применённые права, миграции и версии функций определяет фактическое состояние целевой среды.
- `SETUP.md` в `main` содержит инструкцию для первоначальной установки. Для существующих сред учитывать [правки PR #30](https://github.com/nika96830-ui/zenk/pull/30), журнал миграций и проверку из `scripts/deployment-preflight.sql`. `docs/deployment-approval.md` содержит исторический пакет и ограничения выкладки.
- PayPro Global — подтверждённый пользователем провайдер коммерческого запуска. [zenk#29](https://github.com/nika96830-ui/zenk/pull/29) содержит отдельный эксперимент Stripe для песочницы. [zang-app#10](https://github.com/nika96830-ui/zang-app/pull/10) — справочный трек, исходники продукта ведутся в `zenk`.

## Архитектура и команды

- Web — React 19, TypeScript и Vite, зависимости npm. Vercel собирает `dist` и направляет клиентские маршруты в `index.html`.
- Mobile — Capacitor 7, обёртка для web-сборки зафиксирована в `capacitor.config.ts`. Физический Safari на iPhone имеет отдельный сценарий в `docs/iphone-safari-no-ai.md`.
- Service и data — Supabase Auth, Postgres с RLS, приватный Storage `recordings` и Deno Edge Functions `process-meeting`, `export-tasks`. Первая вызывает OpenAI для транскрипции и разбора встречи. Доступ к встречам, задачам и аудио идёт с JWT пользователя, серверный доступ применяется к квоте и допуску обработки.
- Delivery — проверенные по `package.json` и `.github/workflows/ci.yml` команды: `npm ci` под Node 22, `npm run dev`, `npx tsc --noEmit`, `npm run build`, `node --test tests/regressions.test.mjs tests/process-meeting.test.mjs tests/cors.test.mjs tests/runtime-keys.test.mjs`. В CI также есть headless Chromium/WebKit, Deno, SQL и изолированный Supabase E2E. Настройку Deno проверять в исходниках конкретного кандидата.
- Пакеты Standard: service, web, mobile, data и delivery. Экосистемных надстроек нет.

## Границы работы

- Инициализация и план охватывают только `AGENTS.md` и `.agents/`. Интерфейс, исходники, настройки поставки и база данных защищены текущим запросом.
- Для production нужны согласованный SHA, точная привязка Vercel–Supabase, проверенная резервная копия, обратимый порядок действий и отдельное разрешение на выкладку. Для платного теста нужен отдельно утверждённый предел расходов. Существующую схему, политики, функции и историю платежей сохранять.
- Публичные клиентские параметры и серверные ключи имеют разные области доступа. OpenAI API key, service role, платёжные секреты, данные встреч и подписанные ссылки хранить вне Git.
- История и область проверок зафиксированы в [снимке фактов](evidence/001-baseline-2026-11-28.md). План и его контракт открыты в [001](plans/001-commercial-launch.md).
