# architecture-black_friday

Проект по масштабированию MongoDB для интернет-магазина "Мобильный мир" (Чёрная пятница).

## Структура проекта

| Директория | Описание |
|---|---|
| `mongo-sharding/` | Шардирование на 2 шарда (без репликации) |
| `mongo-sharding-repl/` | Шардирование + репликация (3 реплики на шард) |
| `sharding-repl-cache/` | Шардирование + репликация + кеширование (Redis) |
| `diagrams.drawio` | Диаграммы архитектуры (5 страниц) |

## Диаграммы (diagrams.drawio)

1. **Шардирование** — базовая схема с 2 шардами
2. **Шардирование + Репликация** — 3 реплики на шард
3. **Шардирование + Репликация + Кеширование** — добавлен Redis
4. **API Gateway + Consul** — масштабирование приложения, Service Discovery
5. **CDN** — CDN Edge-ноды в нескольких регионах

## Быстрый старт (финальная конфигурация)

```shell
cd sharding-repl-cache
docker compose up -d
# Подождите ~20 сек, затем:
./scripts/mongo-init.sh
```

Откройте http://localhost:8080 для проверки.

## Проверка кеширования

```shell
# Первый запрос (~1 сек)
curl -w "\nВремя: %{time_total}с\n" http://localhost:8080/helloDoc/users

# Повторный запрос (< 100 мс, из кеша)
curl -w "\nВремя: %{time_total}с\n" http://localhost:8080/helloDoc/users
```

## Доступные эндпоинты

Swagger: http://localhost:8080/docs
