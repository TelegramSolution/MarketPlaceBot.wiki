1) [Скачайте](https://litecoin.org/ru/#download) и установите кошелек Litecoin

2) В папке с установленным кошельком создайте bat файл со следующим содержимым  

`litecoin-qt.exe -server -rest -rpcuser=root -rpcpassword=toor -rpcport=9332`

![Рисунок 1](https://github.com/TelegramSolution/MarketPlaceBot/blob/master/WikiImg/ltc/1.png)

3) Запустите этот bat файл и дождитесь полной синхронизации базы данных

![Рисунок 2](https://github.com/TelegramSolution/MarketPlaceBot/blob/master/WikiImg/ltc/2.png)

4) Откройте веб интерфейс бота (по умолчанию http://localhost:8080/). И перейдите в настройку Litecoin

![Рисунок 3](https://github.com/TelegramSolution/MarketPlaceBot/blob/master/WikiImg/ltc/3.png)

5) Заполните поля и нажмите сохранить

![Рисунок 4](https://github.com/TelegramSolution/MarketPlaceBot/blob/master/WikiImg/ltc/4.png)

6) Готово. Теперь вы можете принимать платежи с помощью Litecoin. Для каждого заказа будет генерироваться новый адрес

_Данное действие может совершить только владелец бота_