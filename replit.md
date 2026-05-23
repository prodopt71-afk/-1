# Линия Вкуса — Магазин

Интернет-магазин замороженных продуктов «Линия Вкуса» с розничными и оптовыми продажами, каталогом товаров, корзиной, оформлением заказов и административной панелью.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — запустить API-сервер (порт 8080)
- `pnpm --filter @workspace/storefront run dev` — запустить фронтенд (порт 18539)
- `pnpm run typecheck` — полная проверка типов по всем пакетам
- `pnpm run build` — typecheck + сборка всех пакетов
- `pnpm --filter @workspace/api-spec run codegen` — регенерация API-хуков и Zod-схем из OpenAPI спецификации
- `pnpm --filter @workspace/db run push` — применить изменения схемы БД (только dev)
- Требуемые переменные окружения: `DATABASE_URL` — строка подключения к PostgreSQL; `SESSION_SECRET` — секрет сессии

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 19 + Vite 7 + Tailwind CSS v4 + shadcn/ui
- API: Express 5
- DB: PostgreSQL + Drizzle ORM (dev: better-sqlite3 + Drizzle ORM)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (из OpenAPI спецификации)
- Build: esbuild (CJS bundle)
- Routing: wouter

## Where things live

- `artifacts/api-server/src/` — Express API-сервер
  - `routes/` — маршруты (products, orders, auth, categories, pos, inventory, receivables, inquiries, audit, uploads, users, warehouse)
  - `lib/` — вспомогательные модули (db, auth, email, upload)
  - `index.ts` — точка входа
- `artifacts/storefront/src/` — React-приложение
  - `pages/` — страницы (Home, Catalog, ProductDetail, Cart, Checkout, OrderConfirmation, Wholesale, Contacts)
  - `pages/admin/` — административная панель (Dashboard, Products, Orders, POS, Inventory, Receivables, Inquiries, Audit, Settings, Users, Categories, WarehouseSale)
  - `components/` — переиспользуемые компоненты (ui/*, layout/*)
  - `hooks/` — хуки (use-cart, use-toast)
  - `lib/` — утилиты (format, queryClient)
- `lib/api-spec/` — OpenAPI спецификация (источник правды для API)
- `lib/api-client-react/` — сгенерированные React Query хуки
- `lib/db/` — схема Drizzle ORM

## Architecture decisions

- **Contract-first API**: OpenAPI spec в `lib/api-spec/` → кодогенерация хуков через Orval
- **SQLite в разработке**: better-sqlite3 скомпилирован вручную через node-gyp; в production следует использовать PostgreSQL
- **JWT-аутентификация** для админки: токен хранится в `localStorage` как `admin_token`
- **CartProvider** оборачивает всё приложение через Context API с сохранением в localStorage
- **Tailwind v4** с CSS-переменными для тематизации; основной цвет: HSL 224 76% 38% (синий)

## Product

- Публичный каталог с фильтрацией по категориям и поиском
- Карточки товаров с розничными и оптовыми ценами (пачка/кг/коробка)
- Корзина с сохранением в localStorage
- Оформление заказа с расчётом НДС 20%
- Раздел крупного опта с формой заявки
- Административная панель: управление товарами, заказами, инвентарём, дебиторкой, продажа со склада (накладные с печатью), POS-касса, аудит, пользователи

## User preferences

- Язык интерфейса: русский
- Не использовать эмодзи в коде и комментариях
- Admin login: admin / admin123

## Gotchas

- **better-sqlite3** нужно компилировать вручную после установки:
  `cd node_modules/.pnpm/better-sqlite3@12.10.0/node_modules/better-sqlite3 && PYTHON=$(which python3) node /nix/store/9cyx2v23dip6p9q98384k9v06c96qskb-nodejs-24.13.0/lib/node_modules/npm/node_modules/node-gyp/bin/node-gyp.js rebuild`
- `onlyBuiltDependencies` в pnpm-workspace.yaml включает `better-sqlite3`
- При запуске через воркфлоу порты задаются переменной окружения `PORT`
- API пути не переписываются прокси — сервис обрабатывает полный путь `/api/...`

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
