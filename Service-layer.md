Сервисный слой реализован в пакете [kspt.bank.services](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/main/java/kspt/bank/services). Использованный шаблон проектирования – **Интерфейс предметной области (Domain Facade)**. Такое решение позволяет построить «тонкий» интерфейс «поверх» модели предметной области, не нагружая сервисный слой бизнес-логикой и в то же время изолируя эту логику от слоя представления. В качестве реализации шаблона "Фасад" выступает класс [BankVaultFacade](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/BankVaultFacade.java). Объекты-значения для обмена данными со слоем представления собраны в пакет [kspt.bank.dto](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/main/java/kspt/bank/dto).

На этом уровне был использован фреймворк Spring Boot версии 2.0.2 для следующих целей:
- реализация механизма внедрения зависимостей (Dependency Injection);
- использование средств сериализации и десериализации данных в формат JSON;
- внедрение веб-сервера и веб-клиента для реализации внешних интеграций;
- упрощение конфигурации приложения (например, переключение между InMemory- и Database-хранилищами путем задания параметров в application.properties).

Конфигурации приложения представлены классами из пакета [kspt.bank.config](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/main/java/kspt/bank/config).

Отдельно вынесены классы, необходимые для аутентификации пользователей по логину и паролю, - пакет [kspt.bank.recognition](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/main/java/kspt/bank/recognition), а также класс [LoginService](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/LoginService.java).

В слое служб также был реализован механизм управления транзакциями - за это отвечает класс [TransactionManager](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/TransactionManager.java), который предоставляет удобные методы, для того чтобы выделить фрагменты кода, которые следует выполнять в рамках одной транзакции, которая подтверждается при успешном выполнении и откатывается при возникновении каких-либо исключений.

Взаимодействие с внешними интеграциями также реализовано в сервисном слое с помощью следующих классов:
- [PaymentService](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/PaymentService.java) - служба для взаимодействия с платежной системой.
- [WebServer](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/WebServer.java) - класс, реализующий внешнюю интеграцию в качестве источника данных.
- [WebTimeService](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/WebTimeService.java) - класс, реализующий внешнюю интеграцию в качестве приемника данных.

Класс [BankVaultCoreApplication](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/BankVaultCoreApplication.java) содержит методы для управления жизненным циклом приложения (запуск, завершение).