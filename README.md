# AudioSlide

Backend для создания видео из изображения и аудиофайла и публикации на YouTube. Сервисы принимают медиа и метаданные, рендерят видео через FFmpeg и передают задачи через RabbitMQ. Поддерживаются шаблоны метаданных и расписание публикаций.

## Возможности

- Вход через Google и подключение YouTube.
- Загрузка изображения, аудио и метаданных видео.
- Рендер видео 1920 × 1080 с сохранением пропорций изображения и чёрными полями при необходимости.
- Публикация на YouTube и настройка расписания по дням недели и часовому поясу.
- Создание, просмотр и удаление шаблонов метаданных.
- Сбор журналов через Grafana Alloy и Loki с просмотром в Grafana.

## Структура проекта

| Каталог | Назначение |
| --- | --- |
| `gateway` | API Gateway, единая точка входа |
| `auth` | Вход через Google и работа с сессиями |
| `upload` | Приём файлов и метаданных, хранение записей о видео |
| `video` | Рендер видео с помощью FFmpeg |
| `youtube` | Загрузка готового видео на YouTube |
| `template` | Управление шаблонами метаданных |
| `schedule` | Настройка и расчёт дат публикации |
| `logs-and-metrics` | Конфигурация Alloy и источников данных Grafana |

Для хранения файлов используется MinIO, для данных сервисов — PostgreSQL. Обмен событиями между сервисами организован через RabbitMQ.

## Локальный запуск

Понадобятся JDK 21 и Docker с Docker Compose. Для сборки используется Maven Wrapper из каждого сервиса.

### 1. Настройте окружение

Создайте файл `.env` рядом с `docker-compose.yml`. Укажите значения для переменных ниже. Для работы с Google и YouTube понадобятся данные OAuth-клиента Google. В настройках клиента укажите URI перенаправления `http://localhost:8085/login/oauth2/code/google`.

```dotenv
AUTHDBUSER=
AUTHDBPASSWORD=
UPLOADDBUSER=
UPLOADDBPASSWORD=
TEMPLATEDBUSER=
TEMPLATEDBPASSWORD=
SCHEDULEDBUSER=
SCHEDULEDBPASSWORD=
RABBITUSER=
RABBITPASSWORD=
MINIOROOTUSER=
MINIOROOTPASSWORD=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
JWT_PRIVATE_KEY=
JWT_PUBLIC_KEY=
SERVICE_YOUTUBE_SECRET=
GOOGLE_TOKEN_ENC_KEY=
GOOGLE_TOKEN_ENC_SALT=
```

Заполните переменные значениями для своего окружения. Не публикуйте `.env` и реальные учётные данные в репозитории.

### 2. Соберите сервисы

Выполните из корня репозитория в PowerShell на Windows.

```powershell
foreach ($service in 'auth','upload','video','youtube','gateway','template','schedule') {
    Push-Location $service
    try {
        .\mvnw.cmd clean package -DskipTests
        if ($LASTEXITCODE -ne 0) { throw "Ошибка сборки $service" }
    } finally {
        Pop-Location
    }
}
```

Dockerfile каждого сервиса копирует JAR из `target`, поэтому сначала нужна сборка Maven. На Linux и macOS используйте `./mvnw clean package -DskipTests` в каждом каталоге сервиса.

### 3. Запустите контейнеры

```sh
docker compose up --build -d
docker compose ps
```

Для просмотра журналов и остановки используйте команды ниже.

```sh
docker compose logs -f
docker compose down
```

При запуске Compose поднимает также базы данных, RabbitMQ, MinIO и компоненты журналирования. Конфигурация Alloy использует Docker socket.

## Локальные адреса

| Назначение | Адрес |
| --- | --- |
| API Gateway | http://localhost:8085 |
| Вход через Google | http://localhost:8085/oauth2/authorization/google |
| Swagger UI | http://localhost:8085/swagger-ui/index.html |
| MinIO Console | http://localhost:9001 |
| RabbitMQ Management | http://localhost:15672 |
| Grafana | http://localhost:3000 |

После входа сервис авторизации по умолчанию перенаправляет браузер на `http://localhost:5173/auth/callback`. Frontend в этом репозитории отсутствует. Адрес можно настроить переменной `FRONTEND_CALLBACK_URL` при запуске сервиса `auth`.

## Основные API

Маршруты доступны через Gateway на порту `8085`. Операции с пользовательскими данными требуют авторизации. Схемы запросов и ответов доступны в Swagger UI.

| Метод | Путь | Назначение |
| --- | --- | --- |
| POST | `/upload` | Загрузить изображение, аудио и метаданные |
| POST | `/auth/refresh` | Обновить токены |
| POST | `/template/create` | Создать шаблон |
| GET | `/template` | Получить список шаблонов |
| GET | `/template/{id}` | Получить шаблон |
| DELETE | `/template/{id}/delete` | Удалить шаблон |
| POST | `/schedule/set` | Установить расписание |
| GET | `/schedule` | Получить расписание |
| GET | `/schedule/calculate/{count}` | Рассчитать ближайшие даты публикации |

`POST /upload` принимает `multipart/form-data` с частями `picture`, `audio` и `metadata` (JSON). В конфигурации загрузки установлен лимит 20 МБ на файл и 40 МБ на запрос. Максимальная длительность аудио — 600 секунд.

Пример содержимого части `metadata`

```json
{
  "title": "Моё видео",
  "description": "Описание видео",
  "privacyStatus": "PRIVATE",
  "categoryId": 10,
  "tags": ["music"],
  "madeForKids": false
}
```

Пример тела `POST /schedule/set`

```json
{
  "days": ["MONDAY", "FRIDAY"],
  "time": "18:00:00",
  "zoneId": "Europe/Moscow"
}
```

## Тесты и CI

Для запуска тестов отдельного сервиса выполните `./mvnw test` в его каталоге или `.\mvnw.cmd test` на Windows. Некоторым тестам может потребоваться настроенное окружение сервиса.

GitHub Actions собирает Java-сервисы и Docker-образы при pull request и push в `main` и `develop`. В текущем CI сборка Maven выполняется с `-DskipTests`.
