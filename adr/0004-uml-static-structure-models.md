---
status: proposed
date: 2026-11-26
decision-makers: Архитектор учебного проекта
consulted: Преподаватель ЖЦРПО Д.В. Куприянова
---

# ADR-004: Моделирование статической структуры системы «Трекер финансов» на языке UML 2.5

## Контекст и постановка задачи

К моменту завершения лабораторных работ №3–№5 архитектура системы «Трекер финансов» была описана в SDD v1.1 (высокоуровневые представления `VIEW-CTX`, `VIEW-COMP`, `VIEW-LOG`, `VIEW-PHY`, `VIEW-INF`, `VIEW-DPL`) и поведенческих UML-моделях ЛР5 (`use-case`, `activity-recurring-payment`, `state-monthly-budget`, `sequence-create-transaction`). Однако для перехода к первой итерации реализации (`I1`) требовалось формализовать статическую структуру на уровне спецификации и реализации: зафиксировать контракты доменных сущностей и проектных классов с точностями `BigDecimal`, модульные границы с ациклическим графом зависимостей (DAG) и конкретную топологию развёртывания с артефактами и манифестациями.

## Драйверы решения

- Обеспечение единой трассируемости от требований `SRS v0.2` и поведенческих диаграмм ЛР5 до будущих пакетов Java/Spring Boot, JavaFX и мобильных клиентов.
- Проверка отсутствия циклических зависимостей между серверными модулями ещё до написания кода.
- Изоляция чистой финансовой математики (`BudgetPolicy`, `BigDecimal`, `Clock`) от инфраструктуры Spring для детерминированного модульного тестирования.
- Единообразная фиксация моделей как в текстовом виде (`PlantUML`, формат `.puml`) для диффов в Git, так и в графическом формате (`draw.io`, `.drawio`) для включения в отчёт по СТП БГУИР.

## Рассмотренные варианты

1. **Единый комплект из трёх структурных UML-диаграмм (`class-diagram`, `components`, `deployment`) в связке `.puml` + `.drawio`.**
2. Разделять статическую модель классов на две отдельные схемы (`class-domain` и `class-transaction-budget`), дублируя сущности и усложняя навигацию.
3. Ограничиться одной обзорной диаграммой классов без выделения модульных портов и артефактов развёртывания.

## Итог решения

Выбран вариант 1. В состав статической модели включены три структурные диаграммы в каталоге `/docs/lab6/uml/`:
- `class-diagram` — единая слоистая диаграмма классов системы (контроллеры и запросы, прикладные сервисы, репозитории, доменные политики/интерфейсы, доменные сущности и вспомогательные компоненты);
- `components` — диаграмма компонентов трёхклиентной архитектуры (`«subsystem» Клиентский интерфейс`, `«subsystem» Прикладная логика` — `FinanceTrackerBackend`, внешние `PostgreSQL 16` и `«external» Служба Push ОС`);
- `deployment` — диаграмма развёртывания клиентских устройств, сервера приложения с составным артефактом `finance-tracker-backend.jar` и сервера базы данных PostgreSQL 16.

### Механизмы построения диаграмм

Каждая структурная диаграмма выведена детерминированно из существующих артефактов проекта:
1. **Единая диаграмма классов (`class-diagram`)**:
   - построена в слоистой ортогональной компоновке без внешней рамки: верхний уровень — контроллеры и служба запросов (`AuthController`, `TransactionController`, `ReportQueryService`, `BudgetController`); второй уровень — прикладные сервисы (`AuthService`, `TransactionService`, `CategoryMatcher`, `BudgetLimitService`, `BudgetNotificationService`) и фоновый сервис `RecurringPaymentService` внизу; третий уровень — репозитории доступа к данным (`UserRepository`, `TransactionRepository`, `CategoryRepository`), чистая политика расчёта лимита `BudgetPolicy` и интерфейс `«interface» PushGateway`; нижние уровни — доменные сущности из `VIEW-INF` (`AppUser`, `Transaction`, `Category`, `MonthlyBudget`, `Account`, `CategoryRule`, `RecurringPayment`, `Notification`) и реализация шлюза уведомлений `FcmApnsPushSender`;
   - линии жизни и сообщения диаграммы последовательности ЛР5 (`sequence-create-transaction`) напрямую перенесены в цепочку зависимостей `TransactionController ..> TransactionService ..> TransactionRepository / CategoryMatcher / BudgetLimitService` и методы (`createTransaction()`, `findActiveAccountForUpdate()`, `matchCategory()`, `recalculateBudget()`, `notifyThreshold()`);
   - логика расчёта порогов 80% и 100% и банковского округления `BigDecimal` вынесена в класс `BudgetPolicy` с передачей `Clock`, а отправка Push-уведомлений абстрагирована интерфейсом `PushGateway` с реализацией `FcmApnsPushSender` (`..|>`);
   - жизненный цикл данных из реляционной модели `VIEW-INF` зафиксирован композициями (`AppUser ◆ Account`, `AppUser ◆ MonthlyBudget`, `Category ◆ CategoryRule`, `MonthlyBudget ◆ Notification`) и ассоциациями с кратностями (`Account 1 — 0..* Transaction`, `Account 1 — 0..* RecurringPayment`, `Category 0..1 — 0..* Transaction`).
2. **Диаграмма компонентов (`components`)**:
   - клиентский слой `VIEW-CTX` и `VIEW-COMP` выделен в подсистему `«subsystem» Клиентский интерфейс` (`Desktop (JavaFX 21) / Android (Compose) / iOS (SwiftUI)`) с внешними точками входа `UI авторизации` и `UI финансов` и внутренними компонентами `Auth UI` и `Main Finance App`;
   - сервер `FinanceTrackerBackend` представлен подсистемой `«subsystem» Прикладная логика` с тремя крупными внутренними компонентами (`Auth / Users`, прикладное ядро `Accounts / Transactions / Categorization / Budget / Recurring / Reports` и `Notifications / Push Adapter`), граничными портами, сборками «шар – гнездо» (`IAuth`, `ITransactions / IBudget`, `PushGateway`) и вызовами внешних систем `PostgreSQL 16` (`SQL / JDBC`) и `«external» Служба Push ОС` (`FCM / APNs HTTPS`).
3. **Диаграмма развёртывания (`deployment`)**:
   - физическая топология `VIEW-PHY` и `VIEW-DPL` представлена четырьмя узлами `«device»` (*Настольный ПК*, *Смартфон пользователя*, *Сервер приложения*, *Сервер базы данных*), вложенными средами выполнения `«executionEnvironment»` (*JVM 21 / JavaFX 21*, *Android / iOS*, *Java 17 / Spring Boot 3*, *PostgreSQL 16*), артефактами `«artifact»` (`finance-tracker-desktop.jar`, `finance-tracker.apk / .ipa`, составной `finance-tracker-backend.jar`, `Схема базы financetracker`), папками `«folder»` (`BOOT-INF/classes` и `BOOT-INF/lib` с библиотеками `«library»`), каналами связи `HTTPS` и `JDBC`, а также связью `«manifest»` к подсистеме `«subsystem» FinanceTrackerBackend`.

### Механизмы связи между моделями

| № | Исходный элемент модели (SRS / ЛР5 / SDD) | Целевой элемент структуры (ЛР6) | Правило трассировки и контроля |
|---:|---|---|---|
| 1 | Таблица БД (`VIEW-INF`) и сущность ERD | Сущность на диаграмме классов (`class-diagram`) | Имена таблиц и полей (`snake_case`) отображаются 1-к-1 в классы и атрибуты (`camelCase`) |
| 2 | Ограничение каскадного удаления `ON DELETE CASCADE` и ссылки внешних ключей | Композиция (`◆`) и ассоциация с кратностями в `class-diagram` | Каскадно удаляемые сущности связаны композицией, архивируемые справочники с проводками — ассоциацией с кратностями (`1` / `0..*`, `0..1` / `0..*`) |
| 3 | Линия жизни (`lifeline`) на Sequence Diagram | Контроллер, сервис и репозиторий в `class-diagram` | Каждый участник взаимодействия имеет соответствующий класс на слоеной диаграмме |
| 4 | Сообщение на Sequence Diagram / переход State Machine | Метод класса или интерфейса (`class-diagram`) | Имя сообщения совпадает с сигнатурой метода (`matchCategory()`, `recalculateBudget()`, `disable()`) |
| 5 | Модуль / слой из `VIEW-COMP` и `VIEW-LOG` | Компонент (`components`) и группа классов в `class-diagram` | Внутренние компоненты подсистемы `Прикладная логика` (`Auth / Users`, `Accounts / Transactions / ...`, `Notifications / Push Adapter`) группируют классы из `class-diagram` |
| 6 | Внешняя граница взаимодействия (`VIEW-INTF`, БД, Push) | Порт и соединитель «шар – гнездо» | Вход/выход подсистем и внешних систем проходит через граничные порты с интерфейсами `IAuth`, `ITransactions / IBudget`, `SQL / JDBC`, `FCM / APNs HTTPS` |
| 7 | Зависимость между прикладными блоками | Внутренний сборочный соединитель (`PushGateway`) | Межкомпонентные связи образуют ациклический направленный поток от `Клиентский интерфейс` к `Прикладная логика`, `PostgreSQL 16` и `Служба Push ОС` |
| 8 | Физический хост, клиентское устройство и СУБД | Узел `«device»` и `«executionEnvironment»` | Четыре узла `«device»` (*Настольный ПК*, *Смартфон пользователя*, *Сервер приложения*, *Сервер базы данных*) с соответствующими средами выполнения и каналами `HTTPS` / `JDBC` |
| 9 | Собранный исполняемый файл / пакет ОС | Артефакт `«artifact»` и связь `«manifest»` | Составной артефакт `finance-tracker-backend.jar` манифестирует подсистему `«subsystem» FinanceTrackerBackend` |
| 10 | Внутреннее содержимое сборки и зависимости | Папки `«folder»` и библиотеки `«library»` | Внутри `finance-tracker-backend.jar` выделены `BOOT-INF/classes` (`Классы приложения`, `Миграции и контракты`) и `BOOT-INF/lib` (`Spring Boot 3 / JPA / JWT`, `Драйвер PostgreSQL JDBC`) |

### Проверка сквозной согласованности моделей

1. **Сценарий «Порог месячного лимита 80% / 100% и Push-уведомление» (`UC-04`, `UC-08`, `REQ-FUNC-013..014`):**
   - На диаграмме состояний ЛР5: переход *Норма → Предупреждение* или *Лимит превышен* с эффектом `/ уведомить`; на диаграмме последовательности ЛР5: вызов `63: notifyThreshold(userId, status)` в `:PushService`.
   - На единой диаграмме классов ЛР6: метод `BudgetLimitService.recalculateBudget()` вызывает `BudgetPolicy.evaluate()`, проверяет `BudgetPolicy.shouldNotify(prev, next)`, затем `BudgetNotificationService.notifyThreshold()` отправляет оповещение через интерфейс `PushGateway` (реализация `FcmApnsPushSender`) и сохраняет сущность `Notification` (композиция от `MonthlyBudget`).
   - На диаграмме компонентов и развёртывания: вызов проходит через внутренний сборочный соединитель `вызов PushGateway` к компоненту `Notifications / Push Adapter` и через выходной порт во внешнюю `«external» Служба Push ОС` (`FCM / APNs HTTPS`), а программный код размещён в каталоге `BOOT-INF/classes` составного артефакта `finance-tracker-backend.jar` на узле `Сервер приложения`.
2. **Сценарий «Автокатегоризация по подстрокам и блокировка активного счёта» (`UC-03`, `UC-10`, `REQ-FUNC-011`):**
   - На диаграмме последовательности ЛР5: вызов `TransactionRepository.findActiveAccountForUpdate(accountId, userId)` и при `categoryId == null` обращение к `:CategoryMatcher.matchCategory(userId, desc, kind)`.
   - На диаграмме классов ЛР6: `TransactionService` зависит от `TransactionRepository` и `CategoryMatcher`, который через `CategoryRepository.findActiveRules(userId)` загружает правила `CategoryRule` (композиция от `Category`, метод `matches(description)`).
   - На диаграмме компонентов: сценарий инкапсулирован в компоненте `Accounts / Transactions / Categorization / Budget / Recurring / Reports`, принимающем запросы от `Main Finance App` по `ITransactions / IBudget` и обращающемся к `PostgreSQL 16` по `SQL / JDBC`.

## Плюсы и минусы вариантов

| Вариант | Плюсы | Минусы |
|---|---|---|
| Комплект из 3 диаграмм (`class-diagram`, `components`, `deployment`) | Вся статическая структура классов видна на одной схеме без дублирования, плюс полная трассировка к компонентам и узлам развёртывания | Требует аккуратной слоистой компоновки для сохранения читаемости |
| Две раздельные диаграммы классов | Менее плотная сетка на отдельном листе | Разрывает связи сервисов/репозиториев с сущностями, дублирует классы |
| Только обзорная диаграмма классов | Меньше трудозатрат на этапе ЛР6 | Не видны контракты портов и привязка артефактов к контейнерам |

## Дополнительная информация

- Связанные диаграммы: [`class-diagram`](../lab6/uml/class-diagram.puml), [`components`](../lab6/uml/components.puml), [`deployment`](../lab6/uml/deployment.puml).
- Связанные документы: [SDD v1.2](../../sdd/sdd.md), [SRS v0.2](../../srs/srs.md), [Глоссарий v1.1](../lab5/glossary.md), [Отчёт ЛР6](../lab6/lab6-report.md).
- Статус `proposed` до завершения приемочных испытаний релиза 1.0 (итерация `I4`).
