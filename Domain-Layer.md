Слой бизнес-логики реализован в пакете [kspt.bank.domain](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/main/java/kspt/bank/domain).

При реализации слоя бизнес-логики использовался шаблон **"Модель предметной области"** (Domain Model), позволяющий распределить логику между объектами, сделать приложение масштабируемым и выразить алгоритмы на языке, более близком к естественному по сравнению с такими паттернами, как "Сценарий транзакции" (Transaction Script) или "Модуль таблицы" (Table Module).

Ключевые моменты предложенной реализации:
- объекты-сущности и объекты-значения собраны в пакете [kspt.bank.domain.entities](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/main/java/kspt/bank/domain/entities), сущности обладают числовыми идентификаторами.
- каждому из бизнес-процессов поставлен в соответствие класс, инкапсулирующий методы, которые реализуют этот бизнес-процесс:
  - [CellApplicationInteractor](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/domain/CellApplicationInteractor.java) - "Заявка на получение банковской ячейки"
  - [CellManipulationInteractor](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/domain/CellManipulationInteractor.java) - "Положить/изъять ценность из ячейки"
  - [LeasingControlInteractor](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/domain/LeasingControlInteractor.java) - "Истечение срока аренды ячейки"
- в качестве хранилища ячеек используется класс [Vault](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/domain/Vault.java), реализованный как "Одиночка" (Singleton) с учётом потокобезопсности.
- ряд вспомогательных классов ([PriceCalculator](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/domain/PriceCalculator.java), [ClientPassportValidator](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/domain/ClientPassportValidator.java), [LeasingController](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/domain/LeasingController.java) и др.) используются для реализации отдельных частей бизнес-логики, необходимых для работы приложения.
- все перечисления вынесены в пакет [kspt.bank.enums](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/main/java/kspt/bank/enums).

Для проверки корректности работы бизнес-логики было написано 76 **модульных тестов** (включая параметризованные) в пакете [kspt.bank.domain](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/test/java/kspt/bank/domain). Отчет по покрытию, сгенерированный IntelliJ IDEA:

![Coverage](https://github.com/wndrws/bank-vault/blob/master/images/domain_test_coverage.png)

Специальные тесты для бизнес-процессов собраны в пакете [kspt.bank.domain.bp](https://github.com/wndrws/bank-vault/tree/master/bank-vault-core/src/test/java/kspt/bank/domain/bp):
1. [Заявка на получение банковской ячейки](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/test/java/kspt/bank/domain/bp/ApplyForCellTest.java)
2. [Положить/изъять ценность в ячейку](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/test/java/kspt/bank/domain/bp/ManipulationTest.java)
3. [Истечение срока аренды ячейки](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/test/java/kspt/bank/domain/bp/LeasingExpiryTest.java)