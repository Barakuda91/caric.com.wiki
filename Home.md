<VirtualHost *:80>
	ServerAdmin admin@caric.com
	ServerName caric.com
	ServerAlias www.caric.com
    DocumentRoot /var/www/caric.com
 
    RewriteEngine off
 
    <Location />
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} -s [OR]
        RewriteCond %{REQUEST_FILENAME} -l [OR]
        RewriteCond %{REQUEST_FILENAME} -d
        RewriteRule ^.*$ - [NC,L]
        RewriteRule ^.*$ /index.php [NC,L]
    </Location>
</VirtualHost>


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
