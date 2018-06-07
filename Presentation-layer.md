**Слой представления** вынесен в отдельный модуль [bank-vault-ui](https://github.com/wndrws/bank-vault/tree/master/bank-vault-ui) и реализован на языке Kotlin с использованием JavaFX-фреймворка **TornadoFX** для создания графического интерфейса программы. При реализации слоя представления использовался шаблон проектирования __Model-View-Controller__ (MVC).

Использование MVC позволяет отделить логику, заключенную на доменном уровне, от представления. Классы-контроллеры из пакета [kspt.bank.controllers](https://github.com/wndrws/bank-vault/tree/master/bank-vault-ui/src/main/kotlin/kspt/bank/controllers) играют роль связующего звена между классами-представлениями из [kspt.bank.views](https://github.com/wndrws/bank-vault/tree/master/bank-vault-ui/src/main/kotlin/kspt/bank/views) и службами, защищая первые от возможных исключений на нижележащий уровнях и обеспечивая смену представлений и обновление данных при изменении их состояния.

Далее приведены снимки экрана, которые имели место при взаимодействии пользователей с разработанным приложением.

### Вход в приложение

![Начальный экран](https://github.com/wndrws/bank-vault/blob/master/images/ui-login.png)

![Валидация полей](https://github.com/wndrws/bank-vault/blob/master/images/ui-login-req.png)

![Попытка войти без регистрации и смс](https://github.com/wndrws/bank-vault/blob/master/images/ui-login-not-reg.png)

![Регистрация](https://github.com/wndrws/bank-vault/blob/master/images/ui-login-reg.png)

![Календарь](https://github.com/wndrws/bank-vault/blob/master/images/ui-login-reg-calendar.png)

![Серийный номер неверный](https://github.com/wndrws/bank-vault/blob/master/images/ui-login-reg-filled.png)

![Сообщение об ошибки в серийном номере](https://github.com/wndrws/bank-vault/blob/master/images/ui-login-reg-err.png)

![Исправление](https://github.com/wndrws/bank-vault/blob/master/images/ui-login-reg-filled-corr.png)
