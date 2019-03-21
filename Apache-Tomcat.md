Tomcat е Java сървър с отворен код, предоставен от Apache, той е най-популярният сървър за приложения за Java среда. 

Нуждаем се от Tomcat не работи без java, така че 
Преди да инсталирате tomcat на машината, трябва да инсталирате съвместима версия на JDK и настройка на JAVA_HOME (Edit the system environment variables). Както java, така и tomcat версиите трябва да са съвместими, затова препоръчвам винаги да инсталирате една и съща версия за java и tomcat.

1. От страницата на платформата изтеглете инсталационен файл за Apache Tomcat
https://tomcat.apache.org/download-90.cgi

2. Инсталираите tomcat като услуга и Windows

3. По време на инсталацията в стъпката за конфигурация можете да зададете името на услугата, порта за изключване и работния порт на tomcat, по подразбиране tomcat работи на порт 8080 който е стандартен порт за рапота с TCP/HTTP, след инсталация тези настроики могат да бъдат променени.
След завършване на инсталацията, tomcat може да бъде намерена в “C:\Program Files\Apache Software Foundation\Tomcat 8.5”.
Ако отворите услугите на Windows (Services), ще намерите нова услуга, наречена Apache Tomcat X.x TomcatX, можете да променете типа на стартиране на Автоматично, за да се стартира с пускането на Windows

# IntelliJ IDEA – Run/debug Уеб приложения с Tomcat

1. От File –>> Settings –>> Type Plugin –>> изберете Tomcat and TomEE Integration. за да инсталирата добавката за Tomcat
2. От Run –>> Edit Configurations…  
- Натиснете иконата + и изберете Tomcat Server –>> Local
- Кликнете върху раздела „Deployment“ и иконата +, за да изберете версия за отстраняване на грешки: "spring-mvc-file-upload:war exploded"
Кликнете върху раздела „Server“ изберрете услугата Tomcat и действие при "Update" изберете "Update classes and resources"
Панела Application Server трябва да съдържа инстанцията на Tomcat