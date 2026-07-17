# Тестовое задание Web + Nginx

Простое веб-приложение с nginx в качестве reverse proxy, развернутое в Docker-контейнерах.

## Структура проекта
test_task/
    backend/
        Dockerfile
        app.py
    nginx/
        nginx.conf
    docker-compose.yml
    README.md

test_task/
├── backend/
│ ├── Dockerfile
│ └── app.py
├── nginx/
│ └── nginx.conf
├── docker-compose.yml
└── README.md

## Как запустить проект

### Требования
- Docker
- Docker Compose

### Установка и запуск

1. Клонируйте репозиторий:
```bash
git clone https://github.com/Wizard-leonid/test-task
cd test_task
```
2. Запустите контейнеры:
```bash
docker compose up --build
```
3. Приложение доступно по адресу http://localhost

### Проверка работоспособности

1. Откройте браузер и перейдите по http://localhost

2. Или используйте curl

Ожидаемый результат: "Hello from Effective Mobile!"

Примечание: если вы запускаете контейнеры на удалённом сервере - используйте его ip адрес вместо localhost

## Схема проекта

                    INTERNET
                       │
                       ▼
                ┌─────────────┐
                │   Nginx     │  Порт 80
                │  (Proxy)    │  (публикуется наружу)
                └─────────────┘
                       │
                       │ proxy_pass
                       │
                       ▼
                ┌─────────────┐
                │   Backend   │  Порт 8080
                │  (Python)   │  (только внутренняя сеть)
                └─────────────┘
