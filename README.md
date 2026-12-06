# Цифровой деканат (Dekanat)

> **Концепт студенческого портала самообслуживания для конкурса MGIMO × AI Challenge (трек Vibe-Coding, ноябрь 2026).**  
> **Дисклеймер**: Учебный/конкурсный концепт. Не является официальным сервисом ИГУ. Все персональные данные, оценки и регламенты вымышлены.

[![Status](https://img.shields.io/badge/Status-Archived%20(Contest%20Showcase)-slate?style=flat-square)](#)
[![Stack](https://img.shields.io/badge/Next.js%2016-React%2019%20%7C%20TS-black?style=flat-square)](#%EF%B8%8F-%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9-%D1%81%D1%82%D0%B5%D0%BA)
[![Database](https://img.shields.io/badge/Supabase-Postgres%2017%20%2B%20pgvector-3ECF8E?style=flat-square)](#%EF%B8%8F-%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9-%D1%81%D1%82%D0%B5%D0%BA)
[![Mobile Ready](https://img.shields.io/badge/Mobile-%E2%89%A5360px%20%2B%20PWA%20%2B%20MAX-indigo?style=flat-square)](#-%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D0%B5-%D0%B8%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D1%8B%D0%B5-%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D1%8F)

Мобильно-ориентированный full-stack портал цифрового деканата: единое окно для расписания пар, электронной зачётной книжки с расчётом GPA и риска отчисления, онлайн-заказа официальных PDF-справок со статусами в реальном времени и регуляторного AI-ассистента на базе гибридного RAG (`pgvector`).

> **Примечание о статусе стенда**: Боевой сервер на Yandex Cloud (`153.51.174.89`) и облачная БД Supabase работали в течение всего конкурсного окна и были планово выведены из эксплуатации после объявления итогов (`TICKET-09`), чтобы исключить облачный биллинг. Полный разбор процесса разработки доступен в отчёте [**docs/PROCESS.pdf**](docs/PROCESS.pdf), а интерфейс представлен в галерее ниже и полностью воспроизводится локально.

---

## 📸 Галерея интерфейса

Скриншоты сняты с боевого продакшен-стенда:

| Экран входа и 1-клик роли | Главный дашборд студента |
| :---: | :---: |
| ![Экран входа](docs/screenshots/01-login-screen.png) | ![Дашборд](docs/screenshots/02-dashboard-hero.png) |
| **Расписание на неделю** | **Шторка дисциплины (ДЗ, БРС, СДО)** |
| ![Расписание](docs/screenshots/03-schedule-week.png) | ![Шторка предмета](docs/screenshots/04-subject-drawer.png) |
| **Электронная зачётная книжка** | **Онлайн-заявки на справки** |
| ![Зачётка](docs/screenshots/05-grades-progress.png) | ![Заявки](docs/screenshots/06-requests-list.png) |
| **Предпросмотр PDF-справки с ЭЦП** | **Регуляторный AI-ассистент (RAG)** |
| ![PDF справка](docs/screenshots/07-certificate-pdf.png) | ![AI-ассистент](docs/screenshots/08-ai-assistant.png) |
| **Очередь сотрудника деканата** | **Оболочка MAX Mini App (Dual-Mode)** |
| ![Панель деканата](docs/screenshots/09-staff-queue.png) | ![MAX Mini App](docs/screenshots/10-max-preview.png) |

---

## 🧩 Ключевые инженерные решения

- **Безопасность и ролевая изоляция (Supabase RLS + IDOR Guard)**:
  - Row Level Security на всех 10 таблицах Postgres 17: студенты изолированы на уровне `auth.uid()`, сотрудники деканата (`role === 'staff'`) перенаправляются в изолированный контур `/staff`.
  - Эндпоинт генерации справок (`/api/requests/[id]/certificate`) проверяет владение заявкой и возвращает `401 / 403 / 200`.
- **Серверная генерация PDF с чистой кириллицей**:
  - `@react-pdf/renderer` v4.9.0 с локальным стеком TrueType-шрифтов Noto Sans (`public/fonts/`), векторной гербовой печатью и штампом ЭЦП (Zero-Mojibake).
- **Гибридный AI-деканат (`pgvector` RAG + Guardrails)**:
  - Семантический поиск по 40 статьям учебных регламентов в Postgres `pgvector`, строгий академический guardrail (вежливый отказ на нецелевые запросы) и детерминированный оффлайн-фоллбэк с точным цитированием статей при недоступности внешнего LLM API.
- **Realtime-синхронизация очереди**:
  - Подписки `supabase_realtime` (`postgres_changes`) на таблицы `requests`, `request_events` и `notifications` — смена статуса сотрудником мгновенно обновляет карточку и вызывает toast-уведомление у студента.
- **Dual-Mode MAX Mini App и PWA**:
  - Адаптер нативного бриджа `lib/max-bridge.ts` (`window.MAXBridge`) для супер-аппа MAX + встроенный веб-симулятор `/max-preview` и нативный Web App Manifest (`/manifest.webmanifest`).
- **Адаптивность Mobile-First ($\ge 360\text{px}$) и WCAG AA**:
  - Плавный контейнер (`max-w-2xl..4xl`), дизайн-токены OKLCH, кастомные селекты (`CustomSelect`), отсутствие горизонтального скролла и вложенных скроллбаров.

---

## 🛠️ Технологический стек

- **Frontend & SSR**: Next.js 16 (App Router, Turbopack), React 19, TypeScript (strict mode)
- **UI & Стилизация**: Tailwind CSS v4, shadcn/ui primitives, `lucide-react`, Sonner, OKLCH palette
- **Документы**: `@react-pdf/renderer` v4.9.0 + локальные шрифты `NotoSans-*.ttf`
- **База данных & Auth**: Supabase Postgres 17, Supabase Auth (`@supabase/ssr`), расширение `pgvector`
- **AI Pipeline**: OpenAI-compatible API + SOCKS5 egress + `pgvector` RAG + оффлайн-фоллбэк
- **Инфраструктура (конкурсный стенд)**: Yandex Cloud VM (Ubuntu 24.04), multi-stage Docker (non-root `nextjs:nodejs`), Caddy 2 (auto-TLS 1.3), GitHub Actions CI/CD
- **Тестирование**: Vitest, ESLint, TypeScript `tsc --noEmit`

---

## 🔑 Тестовые роли (для локального запуска)

После сидирования (`pnpm seed`) на странице `/login` доступны кнопки быстрого входа в 1 клик (пароль для всех вымышленных аккаунтов: `DekanatPass2026!`):

| Роль | Email | Описание профиля |
| :--- | :--- | :--- |
| **Студент 1 (Отличник)** | `student1@dekanat.fake` | Алексей Смирнов (ЦД-23-1), GPA 4.8, без долгов |
| **Студент 2 (С пересдачей)** | `student2@dekanat.fake` | Мария Кузнецова (ЦД-23-1), GPA 3.25, долг по матанализу |
| **Студент 3 (Международник)** | `student3@dekanat.fake` | Анна Иванова (07131-ДБ, ИГУ), GPA 4.67 |
| **Сотрудник деканата** | `staff@dekanat.fake` | Елена Павловна Соколова, модерация очереди заявок |

---

## ⚡ Локальный запуск

### 1. Требования
- Node.js 20+ (рекомендуется 22+)
- `pnpm` 9+
- Проект Supabase (или локальный Supabase CLI) с включённым расширением `vector`

### 2. Установка и настройка окружения
```bash
pnpm install
cp .env.example .env.local
```
Заполните в `.env.local`:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `AI_API_KEY` *(опционально — без ключа работает детерминированный оффлайн-фоллбэк RAG)*

### 3. Миграция, сидирование и запуск
```bash
# 1. Выполните SQL-миграцию supabase/migrations/0001_init.sql в Supabase SQL Editor
# 2. Наполните базу вымышленными данными:
pnpm seed

# 3. Запустите dev-сервер:
pnpm dev
```
Откройте [http://localhost:3000](http://localhost:3000).

---

## 🧪 Проверка качества

```bash
pnpm typecheck   # Проверка строгой типизации TypeScript
pnpm lint        # Линтинг ESLint / Next.js
pnpm test        # Юнит-тесты (Vitest)
pnpm build       # Production standalone-сборка
```

---

## 📚 Документация и архитектура

- 📄 [**docs/PROCESS.pdf**](docs/PROCESS.pdf) — подробный 36-страничный отчёт о процессе разработки ([Markdown-версия](docs/PROCESS.md))
- 🏛️ [**docs/ARCHITECTURE.md**](docs/ARCHITECTURE.md) — схема системы (Mermaid), границы слоёв и ADR
- 🛠️ [**docs/SETUP.md**](docs/SETUP.md) — паспорт инфраструктуры и регламент декомиссии
- 📌 [**docs/STATE.md**](docs/STATE.md) — итоговый статус слоёв платформы
- 📋 [**specs/README.md**](specs/README.md) — реестр спецификаций Spec-Driven Development (`TICKET-01` .. `TICKET-09`)
