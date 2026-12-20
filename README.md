# Starship Warehouse API: песочница для тестирования REST API

> **In English.** A practice REST API for QA engineers: starships, cargo and shipments. FastAPI and PostgreSQL, Swagger UI, Bearer token on some endpoints, rate limits. Good for Postman and API test automation exercises.

Учебный сервис "космический склад": звездолёты, грузы и погрузки. На нём удобно тренировать ручное тестирование API, Postman и автотесты.

## Что можно потренировать

- CRUD: звездолёты и грузы (GET, POST, PUT, DELETE)
- бизнес-логику: погрузка с проверкой грузоподъёмности, отмена погрузки
- переходы статусов: `available`, `maintenance`, `in_flight`, `loading`
- заголовок `Authorization: Bearer` на части методов
- пагинацию (`skip`, `limit`) и лимиты запросов
- ошибки валидации и коды ответов

## Запуск

Нужны Python и PostgreSQL.

```bash
git clone https://github.com/yugoru/qasandbox.git
cd qasandbox
pip install -r requirements.txt
export DATABASE_URL=postgresql://user:password@localhost:5432/qasandbox
python init_db.py        # таблицы и тестовые данные
uvicorn main:app --port 8080
```

Swagger откроется на [localhost:8080/docs](http://localhost:8080/docs). Без базы сервис тоже стартует, но методы, которым нужны данные, работать не будут.

## Ещё для практики

- [qa_kit](https://github.com/yugoru/qa_kit) - локальный тренажёр в Docker: REST, GraphQL, gRPC, SOAP, Kafka, PostgreSQL
- [postmanJSexamples](https://github.com/yugoru/postmanJSexamples) - коллекция автотестов Postman на JavaScript
- [QA Hacking](https://qahacking.ru/) - онлайн-тренажёры для тестировщиков

Автор: [Юлия Горшкова](https://github.com/yugoru), [GradeBuilder S.L.](https://gradebuilder.eu/en/).
