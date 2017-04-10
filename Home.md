CREATE TABLE IF NOT EXISTS `advert` (
  `id` int(11) NOT NULL,
  `description` varchar(4096) NOT NULL COMMENT 'описание',
  `type` tinyint(1) DEFAULT NULL COMMENT 'Состояние предмета',
  `model_id` int(11) DEFAULT NULL,
  `manufacture_id` int(11) DEFAULT NULL,
  `wheel_id` int(11) DEFAULT NULL,
  `tires_id` int(11) DEFAULT NULL,
  `spacers_id` int(11) DEFAULT NULL,
  `user_id` int(11) NOT NULL,
  `price` decimal(15,2) NOT NULL DEFAULT '0.00',
  `currency` tinyint(2) DEFAULT NULL COMMENT 'Валюта',
  `date` int(12) DEFAULT NULL,
  `status` tinyint(1) NOT NULL DEFAULT '1' COMMENT '1 - активное, 2 - неактивное, 3 - удаленное'
) ENGINE=InnoDB AUTO_INCREMENT=12 DEFAULT CHARSET=utf8 COMMENT='таблица объявлений';

--
-- Дамп данных таблицы `advert`
--

INSERT INTO `advert` (`id`, `description`, `type`, `model_id`, `manufacture_id`, `wheel_id`, `tires_id`, `spacers_id`, `user_id`, `price`, `currency`, `date`, `status`) VALUES
(1, 'yumdfgdfg', 2, 1, 344, 1, NULL, NULL, 1, '8000.00', 2, 1490044563, 1),
(2, 'Unlike the .html() method, .text() can be used in both XML and HTML documents. The result of the .text() method is a string containing the combined text of all matched elements. (Due to variations in the HTML parsers in different browsers, the text returned may vary in newlines and other white space.) Consider the following HTML', 1, 1, 348, 2, NULL, NULL, 1, '788.00', 3, 1490209546, 1),
(3, 'Rewrite Router может также использоваться с веб-сервером IIS версии 7.0 и ниже, если .... $compat = new Zend_Controller_Router_Route_Module(array()', 2, 1, 340, NULL, 22, NULL, 1, '250.00', 3, 1490300620, 1),
(4, 'test', 1, 1, 1, NULL, NULL, NULL, 2, '2330.00', 1, 1490300620, 1),
(5, 'uytyutyutyu', 1, 1, 420, NULL, 23, NULL, 1, '1234.00', 1, 1490456042, 3),
(6, 'тест', 2, 1, 408, 3, NULL, NULL, 1, '69087.00', 3, 1490726932, 3),
(7, 'uploadFiles=;;;;;;;;;', 1, 1, 0, 4, NULL, NULL, 1, '12313.00', 1, 1490727194, 1),
(8, '', 1, 1, 0, 5, NULL, NULL, 1, '234.00', 1, 1491053799, 1),
(9, 'rwerwer', 1, 1, 0, 6, NULL, NULL, 1, '234.00', 1, 1491074981, 1),
(10, 'wer werwe weqr qwer', 1, 1, 0, 7, NULL, NULL, 1, '324.00', 2, 1491074994, 1),
(11, 'werwe', 1, 1, 344, 8, NULL, NULL, 1, '55.00', 3, 1491075007, 1);

--
-- Индексы сохранённых таблиц
--

--
-- Индексы таблицы `advert`
--
ALTER TABLE `advert`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT для сохранённых таблиц
--

--
-- AUTO_INCREMENT для таблицы `advert`
--
ALTER TABLE `advert`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT,AUTO_INCREMENT=12;

______________________________________________________________

## Proccess
1) закончить работы по личному кабинету(вкладка сообщения и обьявления(пользователя)

2) страница подача обьявлений (готово front часть) нужна backend часть(nodejs в перспективе пока что php)

3) главная страница допарсить картинки (в приортете)

4) доделать поиск на nodejs 

## Tasks
* [Alexandr](alexandr)

* [Evgeny](evgeny)

***
# Documentation
Тут будем описывать все контроллеры и классы, их методы и свойства. Добавляя новый класс, метод, свойство - добавлять документацию по нему.
## Описание 
* [Процесс загрузки](processLoader) 

## Controllers (PHP)
* [Index](indexController) - Main controller. Responsible for the home page and everything connected with it. Authorization of users. Permissions.

* [Error](errorController) - Reply to posts for error handling.

* [Ajax](ajaxController)

## librarys (PHP)
* [Resourses](resoursesLibrary)

## script.js методы
* **log(mess)** в dev версии сайта (body id="dev") выводит сообщения в консоль.
