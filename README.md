# hw-composetest (Flask + Redis via Docker Compose)

Минимальный пример из официального туториала Docker Docs.

## 🚀 Как запустить

```bash
docker compose up --build
# затем открыть http://localhost:5000
```

После запуска страница покажет счётчик, который увеличивается при каждом обновлении.

## ⏹ Остановка

```bash
Ctrl+C
docker compose down
```

## 🧩 Структура проекта

```
app.py
requirements.txt
Dockerfile
docker-compose.yml
docs/hello.png
```

## 📷 Скриншот результата (docs/hello.jpg)

![Hello](docs/hello.jpg)

## 📚 Описание

Приложение Flask использует Redis как счётчик просмотров.  
Docker Compose запускает два сервиса:
- **web** — Flask-приложение
- **redis** — хранилище данных

