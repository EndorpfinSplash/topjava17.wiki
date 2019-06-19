Welcome to the topjava17 wiki!

Общая информация по обучению
---   Список уроков
https://github.com/JavaWebinar/topjava/tree/doc/doc

-- Сам проект октуда клонировали:

https://github.com/JavaOPs/topjava

https://github.com/JavaOPs/topjava/wiki - раздел помощи


--- Ctrl + Alt + Shift + S -> SDK -> Specify URL (подтянется дефолтный ресурс)
 в дальнейшем при нажатии -> Shift + F1 - приводится сслка на документацию Java Oracle

--- GIT

Для объединения коммитов, которые еще не запушены можно их объеденить в Log консоли Version Control
 для этого:
1) спускаемся вниз до комита с которым хотим всё объединить
2) выбираем Reset current brunch to Here
3) в меню Git Reset выбираем Soft


------------------------------- Tomcat ------------------------------
Установка Томката:

download Apache Tomcat
unpack it into c:\Tomcat

!!! запустить c:\Tomcat\apache-tomcat-9.0.16\bin\startup.bat !!!
в браузере зайти на адрес http://localhost:8080/

-------------------------------------------------------------
создаем приложение:
переходим в каталог для приложений c:\Tomcat\apache-tomcat-9.0.16\webapps\
создаем там каталог для нового приложения app1 c файлом index.jsp
c:\Tomcat\apache-tomcat-9.0.16\webapps\app1\index.jsp

файл должен быть c текстом:
<%="Hello world!"%>

проверяем работу приложения по адресу:
-------------------------------------------------------------
http://localhost:8080/app1/

Томкат менеджер: http://localhost:8080/manager
Чтобы заходить в менеджер в TOMCAT_HOME\conf\tomcat-users.xml нужно добавить
<user username="tomcat" password="tomcat" roles="tomcat,manager-gui,admin-gui"/>


-- MAVEN
https://jsehelper.blogspot.com/2016/05/maven-2.html


-------- GOOGEL javaStyle Guide
https://google.github.io/styleguide/javaguide.html#s5.2.4-constant-names



17 Перед чекином проверяйте свой ченджлист (Ctrl+D на файле из Local Changes - посмотреть что поменялось).
Если там только пробелы/переводы строк, не надо его комитить - делайте файлу Git->revert.
