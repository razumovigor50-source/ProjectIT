# Архитектурное описание

## Контекст
ИС взаимодействует с учебным порталом (контингент), LDAP/SSO (аутентификация), S3 (экспорт), расписанием (дисциплины), SMTP (уведомления).

## Компоненты
SPA → API Gateway → сервисы (Auth, Reference, Grade, Rating, Report, Audit, Integration) → PostgreSQL.

## Данные
Основные сущности: STUDENT, GROUP, DISCIPLINE, MODULE, EVENT, GRADE, RATING, STATEMENT, USER, ROLE, AUDIT_LOG.

## Развертывание
DMZ (Nginx) → App Server (API Gateway + сервисы) → DB Server (PostgreSQL) → Storage (S3). Внешние интеграции по HTTPS.

## Безопасность
RBAC, HTTPS, аудит, шифрование БД, резервное копирование, rate limiting.

## Масштабируемость
Горизонтальное масштабирование сервисов, индексы БД, кэширование справочников.
