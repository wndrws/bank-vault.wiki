Интеграция с внешними системами:
* системой-источником данных – запрос текущего времени из https://timezonedb.com/references/get-time-zone в формате JSON: 
  * реализовано в классе [WebTimeService](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/WebTimeService.java)
  * на сервер отправляются запросы вида 
```
http://api.timezonedb.com/v2/get-time-zone?key=FH2D5XEBSYPA&format=json&fields=timestamp&by=zone&zone=Europe%2FMoscow
```
* системой-приемником данных – реализация внешнего API с помощью встроенного HTTP-сервера (Tomcat):
  * реализовано в классе [WebServer](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/WebServer.java)
  * сервер отвечает на GET-запросы на /apps, выводя список заявок с базовой информацией, например:
```
[ { "id" : 3, "leaseholderName" : "John", "cellName" : "M021", "leasePeriodInDays" : 14, "status" : "APPROVED" } ]
```
* платежной системой – эмуляция через API и файловое хранилище:
  * реализовано в классах [PaymentSystem](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/external/PaymentSystem.java), [Invoice](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/external/Invoice.java), [SimplePaymentSystem](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/external/SimplePaymentSystem.java), [FileBasedPaymentSystem](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/external/FileBasedPaymentSystem.java) и [PaymentService](https://github.com/wndrws/bank-vault/blob/master/bank-vault-core/src/main/java/kspt/bank/services/PaymentService.java)