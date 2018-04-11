Слой бизнес-логики реализован в пакете [kspt.bank.domain](https://github.com/wndrws/bank-vault/tree/master/src/main/java/kspt/bank/domain).

Модульные тесты - https://github.com/wndrws/bank-vault/tree/master/src/test/java/kspt/bank/domain (отчет по покрытию - [coverage](http://prntscr.com/j3la8m)).

Тесты бизнес-процессов:
1. [Заявка на получение банковской ячейки](https://github.com/wndrws/bank-vault/blob/master/src/test/java/kspt/bank/domain/bp/ApplyForCellTest.java)
2. [Положить/изъять ценность в ячейку](https://github.com/wndrws/bank-vault/blob/master/src/test/java/kspt/bank/domain/bp/ManipulationTest.java)
3. [Истечение срока аренды ячейки](https://github.com/wndrws/bank-vault/blob/master/src/test/java/kspt/bank/domain/bp/LeasingExpiryTest.java)