# Домашняя библиотека — проектные диаграммы

Учебный проект **«Веб-приложение домашней библиотеки»**.  
**Статус:** спроектированная концепция, не работающее приложение.

**Цель:** быстрый доступ к библиотеке и чтение книг удалённо.  
**Команда:** Казакевич А. Ю., Тухватуллина Г. М., Билал Заи Мухаммад Васим.  
**Заказчик:** Иванов Д. Ю., СПбПУ Петра Великого.

---

---

## Диаграммы (20 листов)

**BPMN:** `bpmn-bp1-registration`, `bpmn-bp2-upload`, `bpmn-bp3-invitation`, `bpmn-bp4-reading`  
**Use Case:** `use-cases-overview`  
**Class:** `domain-model`, `database-model`  
**Activity:** `activity-auth`, `activity-upload`, `activity-delete`  
**State Machine:** `state-book`, `state-reading`, `state-invitation`, `state-access`  
**Sequence:** `sequence-upload`, `sequence-reading`, `sequence-invitation`  
**Communication:** `communication-reading`  
**Component:** `components`  
**Deployment:** `deployment`

---

## Роли

- **Посетитель** — неавторизованный пользователь
- **Пользователь** — авторизованный пользователь
- **Владелец** — управляет своей библиотекой
- **Гость** — читает библиотеку по приглашению

---

## Документация

- [`defense-guide.md`](defense-guide.md) — памятка к защите, вопросы и ответы, чек-лист.
- [`domain-assumptions.md`](domain-assumptions.md) — 22 проектных допущения.
- [`traceability-matrix.md`](traceability-matrix.md) — трассировка целей, процессов, диаграмм и данных.

---

## Ключевые допущения

- **A-01:** концепция электронная — физических экземпляров и выдачи нет.
- **A-02:** владелец и гость — контекстные роли одного пользователя.
- **A-03:** администратор платформы не нужен.
- **A-12:** стек — Nginx + Flask/Gunicorn + PostgreSQL + локальная ФС.
- **A-22:** Communication-диаграмма добавлена из-за неоднозначности требования.

---

Учебный проект. Диаграммы и описания предназначены для защиты и не являются программной реализацией.
