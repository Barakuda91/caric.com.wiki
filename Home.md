CREATE TABLE IF NOT EXISTS `tires` (
  `id` int(10) NOT NULL,
  `wt` int(3) DEFAULT NULL COMMENT 'ширина шины в мм',
  `ph` int(3) DEFAULT NULL COMMENT 'высота профиля в процентах',
  `t_dia` int(3) DEFAULT NULL COMMENT 'диаметр шины',
  `type` tinyint(1) NOT NULL COMMENT 'Тип шины'
) ENGINE=InnoDB AUTO_INCREMENT=24 DEFAULT CHARSET=utf8 COMMENT='таблица шины';

--
-- Дамп данных таблицы `tires`
--

INSERT INTO `tires` (`id`, `wt`, `ph`, `t_dia`, `type`) VALUES
(1, 155, 30, 12, 1),
(2, 155, 30, 12, 1),
(3, 155, 30, 12, 1),
(4, 155, 30, 12, 1),
(5, 155, 70, 12, 1),
(6, 155, 70, 12, 1),
(7, 155, 70, 12, 1),
(8, 155, 70, 12, 1),
(9, 155, 70, 12, 1),
(10, 155, 70, 12, 1),
(11, 155, 70, 12, 1),
(12, 155, 70, 12, 1),
(13, 155, 45, 12, 1),
(14, 155, 30, 12, 1),
(15, 155, 30, 12, 1),
(16, 205, 40, 17, 3),
(17, 225, 60, 17, 3),
(18, 165, 60, 16, 3),
(19, 185, 55, 20, 3),
(20, 195, 70, 19, 1),
(21, 265, 40, 17, 3),
(22, 155, 30, 12, 2),
(23, 205, 65, 12, 3);

--
-- Индексы сохранённых таблиц
--

--
-- Индексы таблицы `tires`
--
ALTER TABLE `tires`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT для сохранённых таблиц
--

--
-- AUTO_INCREMENT для таблицы `tires`
--
ALTER TABLE `tires`
  MODIFY `id` int(10) NOT NULL AUTO_INCREMENT,AUTO_INCREMENT=24;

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
