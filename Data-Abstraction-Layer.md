Слой источников данных реализован [в ветке Persistence](https://github.com/wndrws/bank-vault/tree/Persistence), пакет [kspt.bank.dao](https://github.com/wndrws/bank-vault/tree/Persistence/src/main/java/kspt/bank/dao) с использованием типового решения **Преобразователь Данных (Data Mapper)**.

Используемая СУБД – PostgreSQL 9.6.2, взаимодействие реализовано через JDBC-драйвер. Схема БД – [db_init.sql](https://github.com/wndrws/bank-vault/blob/Persistence/src/main/resources/db_init.sql).

Изменения, которые были внесены в [тесты бизнес-процессов](https://github.com/wndrws/bank-vault/tree/Persistence/src/test/java/kspt/bank/domain/bp):
- замена реализаций объектов-репозиториев (с InMemory* на Database*);
- добавление родительского класса TestUsingDatabase для соединения с БД и управления транзакциями.