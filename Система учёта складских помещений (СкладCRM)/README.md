# 📦 СкладCRM — Система учёта и эксплуатации складских помещений

*Проектный практикум УрФУ (проект от реального заказчика) | Сентябрь 2026 — н.в.*  
👉 **Мои роли:** `Team Lead` `System Analyst` `UI/UX Designer` `QA / E2E`

Fullstack B2B веб-платформа (с адаптивным интерфейсом и PWA) для автоматизации управления коммерческой складской недвижимостью: паспортизации боксов, ведения договоров аренды, приёма показаний счётчиков (ЖКУ), проверки контрагентов, диспетчеризации сервисных заявок (SLA) и расчёта операционной прибыли (P&L).

### 🔗 Ключевые ссылки проекта
* 🌐 **[Живое демо (GitHub Pages)](https://kozulinanadezhda.github.io/sklad-crm/)** *(автономный демо-режим с быстрым входом под 3 ролями)*
* 💻 **[Основной репозиторий с кодом](https://github.com/KozulinaNadezhda/sklad-crm)**
* 📑 **[Полные спецификации проекта (`/specs`, 7 SDD-документов)](https://github.com/KozulinaNadezhda/sklad-crm/tree/main/specs)** — в т.ч. [модель данных и API-контракт](https://github.com/KozulinaNadezhda/sklad-crm/blob/main/specs/01-domain-data-and-api-contract.md) и [критерии приёмки (QA)](https://github.com/KozulinaNadezhda/sklad-crm/blob/main/specs/06-qa-and-acceptance-criteria.md)
* 📋 **[Доска задач (GitHub Projects)](https://github.com/users/KozulinaNadezhda/projects/3/views/1)**
* 📄 **[Технический документ: Проектирование интерфейсов, Frontend и Backend (PDF)](./%D0%A2%D0%B5%D1%85%D0%BD%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9_%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82_%D0%A1%D0%BA%D0%BB%D0%B0%D0%B4CRM.pdf)**

---

### 🎯 Моя зона ответственности и инженерные результаты
* **Аналитика и спецификации (SDD):** Сбор требований у заказчика, участие в оформлении 7 модульных спецификаций (`/specs`), проектирование ролевой модели RBAC (3 изолированных контура: `manager`, `tenant`, `worker`), определение полей, бизнес-ограничений и критериев приёмки.
* **API, интеграции и целостность данных:** Сверка контрактов 11 роутеров `FastAPI` и JSON-ответов через **Swagger (`/docs`)**; постановка и приёмка бизнес-правил БД — включая проверку контрагентов на долги/ЧС и индекс `EXCLUDE USING gist` в `PostgreSQL`, физически запрещающий пересечение дат договоров аренды одного бокса.
* **Проектирование интерфейсов и документации:** 16 интерактивных вайрфреймов в `Figma`, 12 переиспользуемых компонентов UI-Kit, реализация фронтенда на `React 18` и шаблонов печатных PDF-договоров/P&L (`ReportLab`, генерация ≤ 0.5 сек).
* **Обеспечение качества и приёмка:** Ручное тестирование, ПМИ и автоматизированная проверка сквозных сценариев (**59 автотестов: 23 `pytest` на Backend + 36 E2E `Playwright` на Frontend**, 100% pass).

---

### 📐 Системная архитектура, статусы и интеграции

#### 1. Жизненный цикл ключевых сущностей (UML State Machines)
Статусные модели для **Сервисной заявки (`ServiceRequest`)** с возвратом на доработку и отменой, **Договора (`Contract`)** с контролем очного выезда и скана, а также **Помещения (`Premises`)**.
![UML State Machines](./state_machines.png)

#### 2. Сквозной процесс обработки сервисной заявки (UML Sequence Diagram)
Взаимодействие между `Арендатором`, `Frontend (React)`, `Backend API (FastAPI)`, `PostgreSQL / File Storage`, `Управляющим` и `Рабочим`, включая `alt`-ветвления приёмки и возврата задачи на доработку.
![UML Sequence Diagram](./sequence_service_request.png)

#### 3. Логическая и физическая модель данных (ER-диаграмма, 3НФ)
11 таблиц в `PostgreSQL` (`app_user`, `tenant`, `worker`, `complex`, `building`, `premises`, `contract`, `service_request`, `meter`, `meter_reading`, `file`) с миграциями `Alembic` и защитой от дублирования аренды (`EXCLUDE gist`).
![ER-диаграмма СкладCRM](./er_diagram.png)

### 🛠 Стек проекта
`FastAPI (11 роутеров, Swagger /docs)` · `PostgreSQL (3НФ, gist)` · `SQLAlchemy` · `React 18` · `Playwright (36 E2E)` · `pytest (23)` · `ReportLab` · `Figma` · `CI/CD`