<div align="center">

# TeamFinder

### Найди свою роль. Собери команду. Создай проект.

Университетский проект сервиса для поиска участников<br>
и формирования команд для **pet-проектов, хакатонов и учебных проектов**.

<br>

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge)
![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)

<sub>Целевой технологический стек проекта</sub>

<br><br>

[О проекте](#о-проекте) · [Scope v1](#scope-v1) · [Архитектура](#архитектура) · [Репозитории](#репозитории) · [Команда](#команда) · [Доска проекта](#доска-проекта)

</div>

---

## О проекте

**TeamFinder** объединяет тех, у кого есть идея проекта, и тех, кто хочет присоединиться к команде.

Пользовательский сценарий строится вокруг профиля, навыков и конкретной роли в проекте. Владелец проекта определяет потребности команды и рассматривает заявки, а кандидат выбирает подходящие роли и видит объяснение соответствия своих навыков требованиям.

<table>
<tr>
<td width="50%" valign="top">

### Для участников

Указать навыки и интересующие роли, найти проект и подать заявку на участие.

</td>
<td width="50%" valign="top">

### Для владельцев проектов

Описать идею, определить роли и требования, рассмотреть кандидатов и сформировать команду.

</td>
</tr>
</table>

## Scope v1

> Ниже описан целевой объём первой версии. Перечень не является отчётом о готовности функций.

| Направление | Что входит в первую версию |
| :--- | :--- |
| **Аккаунт и профиль** | Регистрация, вход, профиль пользователя, навыки и интересующие роли |
| **Проекты** | Создание и просмотр проектов, роли в команде и количество мест |
| **Требования к ролям** | Обязательные и желательные навыки — required и nice-to-have |
| **Объяснимый matching** | Сопоставление навыков пользователя с требованиями конкретной роли |
| **Заявки** | Подача, рассмотрение, принятие, отклонение и отзыв |
| **Команда** | Участие через Membership и управление составом команды |
| **Жизненный цикл** | Черновик, набор участников, работа над проектом, завершение или отмена |

### Основной сценарий

```text
Профиль и навыки → Поиск проекта → Выбор роли → Matching
                                                   ↓
                            Команда ← Решение ← Заявка
```

### Принципы формирования команды

- **Заявка ≠ участие.** Application не занимает место; capacity учитывает Membership.
- **Одна заявка на конкретную роль.** При этом можно подать заявки на разные роли одного проекта.
- **Принятие создаёт участие.** Остальные ожидающие заявки пользователя в этом проекте закрываются.
- **Matching помогает принять решение.** Он объясняет соответствие навыков, без ML и сложного процента.
- **Общение — за пределами сервиса.** Встроенный чат не входит в v1.

## Архитектура

**Модульный монолит:** предметные области организуются внутри одного backend-приложения.

Целевая схема взаимодействия:

```text
Frontend
   │
   ▼
API / Controllers
   │
   ▼
Services · бизнес-логика
   │
   ▼
Entity Framework Core
   │
   ▼
PostgreSQL
```

### Целевой технологический стек

> Таблица описывает выбранные технологии и их назначение. Она не означает, что все компоненты уже подключены или реализованы.

| Технология | Назначение в архитектуре |
| :--- | :--- |
| **C# · ASP.NET Core** | Backend и HTTP API |
| **Entity Framework Core** | Работа с данными и миграции |
| **PostgreSQL** | Реляционная база данных |
| **Swagger / OpenAPI** | Описание и исследование API |
| **Docker** | Контейнеризация и воспроизводимое окружение |

## Запуск и документация

Checkpoint 3 защищён. Инструкции и код находятся в основной ветке `develop` каждого репозитория.

[**Запустить приложение →**](https://github.com/TeamFinderProject/teamfinder-docs/blob/develop/demo-guide.md) · [Архитектура](https://github.com/TeamFinderProject/teamfinder-docs/blob/develop/architecture-v1.md) · [API-контракт](https://github.com/TeamFinderProject/teamfinder-docs/blob/develop/api-contracts-v1.md)

## Репозитории

| Репозиторий | Назначение |
| :--- | :--- |
| [**teamfinder-docs**](https://github.com/TeamFinderProject/teamfinder-docs) | Документация, архитектура, API-контракты и план разработки |
| [**teamfinder-backend**](https://github.com/TeamFinderProject/teamfinder-backend) | Серверная часть на ASP.NET Core |
| [**teamfinder-frontend**](https://github.com/TeamFinderProject/teamfinder-frontend) | Клиентская часть и пользовательский интерфейс |

## Команда

| Участник | Роли |
| :--- | :--- |
| [**evgeha52**](https://github.com/evgeha52) | Team Lead · Backend · DevOps · интеграция данных и приложения |
| [**apathyxdsxd**](https://github.com/apathyxdsxd) | Project Manager · Database Engineer · System Analyst |
| [**amrrn**](https://github.com/amrrn) | Frontend · Business Analyst · Designer |

## Процесс разработки

Работа организована через задачи, отдельные ветки и проверку изменений:

```text
Issue → Assignee → Branch → Commits → Pull Request → Review → Merge → Done
```

## Доска проекта

[**Открыть TeamFinder Project / Kanban →**](https://github.com/orgs/TeamFinderProject/projects/1)

Доска проекта для планирования задач и отслеживания хода разработки.

---

<div align="center">

**TeamFinder**<br>
<sub>От идеи — к команде. От команды — к совместному проекту.</sub>

</div>
