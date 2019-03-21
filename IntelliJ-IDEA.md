#Run/debug Уеб приложения с Tomcat

1. От File –>> Settings –>> Type Plugin –>> изберете Tomcat and TomEE Integration. за да инсталирата добавката за Tomcat
2. От Run –>> Edit Configurations…  
- Натиснете иконата + и изберете Tomcat Server –>> Local
- Кликнете върху раздела „Deployment“ и иконата +, за да изберете версия за отстраняване на грешки: "spring-mvc-file-upload:war exploded"
Кликнете върху раздела „Server“ изберрете услугата Tomcat и действие при "Update" изберете "Update classes and resources"
Панела Application Server трябва да съдържа инстанцията на Tomcat