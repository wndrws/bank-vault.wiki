Сервисный слой реализован в пакете [kspt.bank.services](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/main/java/kspt/bank/services). Использованный шаблон проектирования – **Интерфейс предметной области (Domain Facade)**. В качестве реализации шаблона "Фасад" выступает класс [BankVaultFacade](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/BankVaultFacade.java).

На этом уровне был использован фреймворк Spring Boot версии 2.0.2 для следующих целей:
- реализация механизма внедрения зависимостей (Dependency Injection);
- использование средств сериализации и десериализации данных в формат JSON;
- внедрение веб-сервера и веб-клиента для реализации внешних интеграций;
- упрощение конфигурации приложения (например, простое переключение между InMemory- и Database-хранилищами).