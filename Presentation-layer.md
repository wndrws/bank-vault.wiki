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

![Успешный вход](https://github.com/wndrws/bank-vault/blob/master/images/ui-main.png)

### Подача заявки на получение ячейки

![Выбор размера ячейки](https://github.com/wndrws/bank-vault/blob/master/images/ui-choose-cell.png)

![Валидация полей](https://github.com/wndrws/bank-vault/blob/master/images/ui-choose-cell-err.png)

![Выбор ячейки](https://github.com/wndrws/bank-vault/blob/master/images/ui-choose-cell-corr.png)

![Созданная заявка](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-cell-chosen.png)

![Оплатить пока нельзя](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-cell-chosen-dropdown.png)

### Одобрение заявки менеджером

![Одна заявка](https://github.com/wndrws/bank-vault/blob/master/images/ui-manager-1.png)

![Добавление новых заявок](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-more.png)

![Обновление у менеджера](https://github.com/wndrws/bank-vault/blob/master/images/ui-manager-2.png)

![Заявка от другого пользователя](https://github.com/wndrws/bank-vault/blob/master/images/ui-manager-3.png)

![Одобрение](https://github.com/wndrws/bank-vault/blob/master/images/ui-manager-approved.png)

### Оплата аренды

![Можно платить](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-can-pay.png)

![Оплата](https://github.com/wndrws/bank-vault/blob/master/images/ui-pay.png)

![Наличные](https://github.com/wndrws/bank-vault/blob/master/images/ui-pay-cash.png)

![Успешная оплата](https://github.com/wndrws/bank-vault/blob/master/images/ui-paid.png)

![Статус обновлен](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-paid.png)

![Попытка не доплатить](https://github.com/wndrws/bank-vault/blob/master/images/ui-pay-card.png)

![Оплата не прошла](https://github.com/wndrws/bank-vault/blob/master/images/ui-pay-err.png)

![После исправления и повторной оплаты](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-paid-2.png)

### Манипуляции с ценностями

![Можно положить ценность](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-paid.png)

![Положить ценность](https://github.com/wndrws/bank-vault/blob/master/images/ui-put.png)

![Можно изъять](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-get.png)

![Изъяли](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-got.png)

![Проверка размера](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-prec-big.png)

![Не влезает в ячейку](https://github.com/wndrws/bank-vault/blob/master/images/ui-main-prec-big-err.png)
