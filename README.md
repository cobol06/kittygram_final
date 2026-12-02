# Практическая работа №4 — контейнеры и CI для Kittygram

Kittygram — приложение для публикации фотографий котов и их достижений.
Бэкенд Django REST Framework, фронтенд React, база PostgreSQL 13,
шлюз Nginx. Приложение размещается по пути `/kittygram/`, в том числе
рядом с Taski на одном сервере. Исходный шаблон:
https://github.com/yandex-praktikum/kittygram_final.

Репозиторий работы: https://github.com/cobol06/kittygram_final.
Образы публикуются в Docker Hub пользователя `kedrovka`.

## Локальный запуск

Нужен запущенный Docker Desktop с Docker Compose v2.
Из этой папки выполните:

```bash
cp .env.example .env
# Измените POSTGRES_PASSWORD и SECRET_KEY в .env.
docker compose up -d --build
docker compose exec backend python manage.py createsuperuser
```

Откройте http://localhost:9000/kittygram/.
Админка: http://localhost:9000/kittygram/admin/.
Миграции и collectstatic выполняются при запуске backend.
Контейнер frontend копирует собранный React в общий том и завершается —
это штатное поведение. Шлюз ждёт завершения копирования.

Проверка и остановка:

```bash
docker compose ps -a
docker compose logs backend gateway
docker compose down
```

Тома `pg_data`, `static`, `media` сохраняются после `down`.
В `static` лежат сборка React и отдельная папка `admin_static` для Django.
Не используйте `down -v`, если хотите сохранить данные.

## GitHub Actions и Docker Hub

Скопируйте содержимое этой папки в отдельный репозиторий GitHub.
Workflow `.github/workflows/main.yml` запускается для push и pull request в main.
Он проверяет бэкенд через Ruff, запускает Django-тесты с PostgreSQL,
тесты React и сборку фронтенда. После успешного push в main собирает
и публикует три образа с тегами `latest` и SHA коммита:

- `LOGIN/kittygram_backend`;
- `LOGIN/kittygram_frontend`;
- `LOGIN/kittygram_gateway`.

В Settings → Secrets and variables → Actions добавьте:

- `DOCKERHUB_USERNAME` — логин Docker Hub;
- `DOCKERHUB_TOKEN` — токен с правом записи образов;
- `TELEGRAM_BOT_TOKEN` — токен бота;
- `TELEGRAM_CHAT_ID` — ID чата для уведомлений.

Уведомление Telegram отправляется после публикации всех трёх образов.
Файл `kittygram_workflow.yml` в корне — копия workflow для сдачи работы.
При изменении workflow обновляйте обе копии.
Уведомление будет работать после заполнения секретов. Автоматический SSH-деплой
в workflow не включён: задание описывает автоматические проверки и публикацию
образов; сервер обновляется командами ниже.

## Установка на сервер

На сервере установите Docker и Compose. Скопируйте `.env` и
`docker-compose.production.yml` в отдельную папку Kittygram.
В `.env` задайте реальные ключи и пароли, `DOCKERHUB_USERNAME`,
`ALLOWED_HOSTS` (IP или домен, через запятую) и `CSRF_TRUSTED_ORIGINS`
(например, `http://203.0.113.10` или ваш HTTPS-домен).
Для частных образов сначала выполните `docker login`.

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Добавьте locations из `nginx/host.example.conf` в существующий server-блок
системного Nginx рядом с locations Taski. Затем:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Kittygram будет доступен по `http://IP/kittygram/`, API —
`http://IP/kittygram/api/`. Порт 9000 привязан к localhost, внешний доступ
проходит через системный Nginx. Пути Taski остаются в его server-блоке.
Для обновления повторите `pull` и `up -d`; для фиксированной версии
задайте `IMAGE_TAG` равным SHA опубликованного коммита.

## Проверки без контейнеров

Python 3.12:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt ruff==0.14.9
ruff check backend
cd backend
python manage.py test cats
python manage.py check
```

Без переменных PostgreSQL локальные тесты используют SQLite.
Workflow проверяет работу с PostgreSQL. Для фронтенда нужен Node 18 и npm:

```bash
cd frontend
npm ci
CI=true npm test -- --watchAll=false
PUBLIC_URL=/kittygram npm run build
```

Корневые `tests/` из шаблона содержат проверки реального сервера и Docker Hub.
Для них нужны данные вашей публикации в `tests.yml`; шаблон данных
приведён в `tests.yml.example`. Не подставляйте вымышленные реквизиты.
Эти внешние проверки нельзя считать пройденными до размещения проекта.

## Результат выполнения

Код опубликован в https://github.com/cobol06/kittygram_final.
Проверки бэкенда и фронтенда в GitHub Actions пройдены; три образа
успешно опубликованы в Docker Hub пользователя kedrovka.
Уведомления Telegram настроены через бота @neru_kittygram_ai.
Токены и ID получателя хранятся в GitHub Actions Secrets и не входят в код.

Приложение проверено локально в контейнерах по адресу
http://localhost:9000/kittygram/. На внешнем сервере проект не размещён:
сервера пока нет. Для интернет-размещения используйте инструкции выше.
