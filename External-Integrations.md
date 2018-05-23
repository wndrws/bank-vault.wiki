Интеграция с внешними системами:
* системой-источником данных – запрос текущего времени из https://timezonedb.com/references/get-time-zone в формате JSON: 
  * реализовано в классе [ClientMainView](https://github.com/wndrws/bank-vault/blob/master/bank-vault-ui/src/main/kotlin/kspt/bank/views/ClientMainView.kt)
  * на сервер отправляются запросы вида 
```
http://api.timezonedb.com/v2/get-time-zone?key=FH2D5XEBSYPA&format=json&fields=formatted&by=zone&zone=Europe%2FMoscow
```
* системой-приемником данных – реализация внешнего API с помощью встроенного HTTP-сервера:
  * реализовано в классе [WebServer](https://github.com/wndrws/bank-vault/blob/master/bank-vault-ui/src/main/kotlin/kspt/bank/WebServer.kt)
  * сервер отвечает на GET-запросы на /cellTable, выводя список арендованных ячеек аналогично таблице в окне пользователя:
```
{
  "cells": [
    {"id":1,"status":"CELL_CHOSEN","cellSize":"Малый","leaseEnding":"2018-06-02"},
    {"id":21,"status":"CELL_CHOSEN","cellSize":"Средний","leaseEnding":"2018-06-22"}
  ]
}
```