# Servlet 
Клас който приема заявки и връща отговор. Това може да са заявки за създаване на нов потребител, търсене на данни и резултата е статуса на приключилата заявка

# Жизнен цикъл
- init() - първия метод който се изпълнява при извикване на Servlet от сървъра той се изпълнява само веднъж при първото достъпване на съответния Servlet 
- service() - се изпълнява веднага след успешно приключване на init(). Приема заявката идваща от клиента и извъква съответстващия и метод: doGet, doPost, doPut, doDelete и други
- destroy() - Извиква се при прекратяване работата на Servlet 

### Създаване на проект

1. Избираме Maven създаваме проект от с архитктурем тип maven-архетип-webapp 
2. За GroupId идентифицира проекта форматът ми трябва да е валиден формат за JAVA пакет: com.tuvarna.it
3. За ArtifactId името за jar файла (проекта без специални символи)

Потози начин се създава основната структора на проекта 
- в основната директория се поставят достъпните файлове за клиентския браузъра (HTML, JavaScript, CSS, JSP и други)
- файла /WEB-INF/web.xml в който се описват ресурсите на приложението заедно със Servlets
- директорията WEB-INF/classes/ съдържа всички клас файлове на JAVA
- директорията /WEB-INF/lib/ съдържа JAR файлове използвани в приложението

4. В src/main създаваме папка java в която ще поставяме Servlet класовете и я маркираме като 'Sources Root'

Създайте клас HomeServlet всички Servlet трябва да наследяват класа HttpServlet предоставящ функционалността за създаване на сървърни приложения

Имплементирайки метода 
> public void doGet(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse) throws IOException {
> httpServletResponse.getWriter().print("Hello from servlet");
> } 
Създаваме обработка на Get заявка към съответния Servlet 

5. Конфигуриране на Maven за работа със Servlet в pom.xml
трябва да се добавят свързаните библиотеки и пътя до Tomcat контеинера

` <dependencies>`
     `<dependency>`
        `<groupid>junit</groupId>`
        `<artifactid>junit</artifactId>`
        `<version>3.8.1</version>`
        `<scope>test</scope>`
    `</dependency>`
    `<dependency>`
        `<groupid>javax</groupId>`
        `<artifactid>javaee-api</artifactId>`
        `<version>6.0</version>`
        `<scope>provided</scope>`
    `</dependency>`
 `</dependencies>`
   
` <build>`
    `<finalname>"името на проекта"</finalName>`
    `<plugins>`
        `<plugin>`
           `<groupid>org.apache.tomcat.maven</groupId>`
            `<artifactid>tomcat7-maven-plugin</artifactId>`
            `<version>2.2</version>`
            `<configuration>`
                `<port>8080</port>`
                `<path>/</path>`
             `</configuration>`
        `</plugin>`
        `<plugin>`
           `<groupid>org.apache.maven.plugins</groupId>`
            `<artifactid>maven-compiler-plugin</artifactId>`
            `<configuration>`
                `<source>1.8</source>`
                `<target>1.8</target>`
            `</configuration>`
        `</plugin>`
     `</plugins>`
`</build>`

6. Преди стартираме проекта трябва да добавим нова конфигурация
Run -> Edit Configuration
избираме Maven и добавяме нова конфигурация с име Tomcat и команда 'tomcat7:run'
Като допълнително действие трябва да почистим файловете създадени в предишното стартиране на проекта с команда ' clean'

7. Достъпване на Servlet трябва да добавим в WEB_INF/web.xml описанието на HomeServlet 
`<servlet>`
    `<servlet-name>HomeServlet </servlet-name>`
    `<servlet-class>com.tuvarna.it.HomeServlet</servlet-class>`
`</servlet>`
 
`<servlet-mapping>`
    `<servlet-name>HomeServlet</servlet-name>`
    `<url-pattern>/servlet</url-pattern>`
`</servlet-mapping>`

8. В index.jsp ще добавим линк до HomeServlet
`<a href="servlet">Click here to see servlet</a>`

### Задача
Съставете калкулатор за пресмятане на "Индексът на телесната маса"

1. Създаите Servlet които да заменя метода protected void doPost(HttpServletRequest request, HttpServletResponse response) 
2. От request с getParameter("height") се прочитат подадените данни от клиента който са във формат ключ и стоиност (името на полето за въвеждане и стоиноста му)
3. Резултата да се запише като одговора от Servlet
