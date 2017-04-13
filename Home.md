[production]
phpSettings.display_startup_errors = 0
phpSettings.display_errors = 0
includePaths.library = APPLICATION_PATH "/../library"
bootstrap.path = APPLICATION_PATH "/Bootstrap.php"
bootstrap.class = "Bootstrap"
appnamespace = "Application"
resources.frontController.throwExceptions = 0
resources.frontController.baseUrl = "http://caric.com"
resources.frontController.controllerDirectory = APPLICATION_PATH "/controllers"
resources.frontController.params.displayExceptions = 0
resources.layout.layoutPath = APPLICATION_PATH "/layouts/scripts/"
resources.view[] =
resources.view.helperPath.My_Helper = APPLICATION_PATH "/views/helpers"
resources.db.adapter = "MYSQLI"
resources.db.params.host = "localhost"
resources.db.params.username = "root"

;resources.db.params.password = ""
resources.db.params.password = "1"
resources.db.params.dbname = "db_caric_new"
[staging : production]

[testing : production]
phpSettings.display_startup_errors = 1
phpSettings.display_errors = 1

[development : production]
phpSettings.display_startup_errors = 1
phpSettings.display_errors = 1
includePaths.library = APPLICATION_PATH "/../library"
bootstrap.path = APPLICATION_PATH "/Bootstrap.php"
bootstrap.class = "Bootstrap"
appnamespace = "Application"
resources.frontController.throwExceptions = 1
resources.frontController.baseUrl = "http://caric.com"
resources.frontController.controllerDirectory = APPLICATION_PATH "/controllers"
resources.frontController.params.displayExceptions = 1
resources.layout.layoutPath = APPLICATION_PATH "/layouts/scripts/"
resources.view[] =
resources.view.helperPath.My_Helper = APPLICATION_PATH "/views/helpers"
resources.db.adapter = "MYSQLI"
resources.db.params.host = "localhost"
resources.db.params.username = "root"

;resources.db.params.password = ""
resources.db.params.password = "1"
resources.db.params.dbname = "db_caric_new"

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
