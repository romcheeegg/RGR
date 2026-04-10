# RGR — Робота із версійністю баз даних

## Опис
Розрахунково-графічна робота з використанням Liquibase для керування версіями PostgreSQL бази даних.

## Технології
- Liquibase Community 5.0.2
- PostgreSQL 17 (Docker)
- Java 21

## Запуск
1. Запустити БД: `docker-compose up -d`
2. Перевірити статус: `liquibase status`
3. Застосувати міграції: `liquibase update`
4. Відкат: `liquibase rollbackCount 1`
