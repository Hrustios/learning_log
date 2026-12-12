# Инструкция по развёртыванию Learning Log на сервере

### 1. Подготовка конфигурации
Создайте в корневом каталоге проекта на сервере файл `.env` и укажите в нём настройки вашей среды:

```env
DJANGO_SECRET_KEY=свой_длинный_случайный_секретный_ключ
DJANGO_DEBUG=False
DJANGO_ALLOWED_HOSTS=learning.example.ru,localhost,127.0.0.1
DJANGO_CSRF_TRUSTED_ORIGINS=https://example.ru
SQLITE_PATH=/app/data/db.sqlite3
APP_BIND_IP=127.0.0.1
APP_PORT=8000
```

### 2. Запуск контейнеров
Запуск сборки и старт приложения в фоновом режиме:
```bash
docker compose up -d --build
```

### 3. Проверка статуса и логов
Проверка, что контейнер успешно запустился и работает:
```bash
docker compose ps
docker compose logs --tail=100 web
```

### 4. Открытие сайта
После успешного запуска сайт доступен по адресу `http://127.0.0.1:8000`.
