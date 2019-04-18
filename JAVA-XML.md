# JavaBeans

Е клас за използване на Java обекти в JSP файл. Когато дефинираме клас който ще се използва като JavaBeans клас.
1. Трабва да имплементират Serializable
2. Трябва да имат публичен конструктор без аргоменти
3. Тррябва да имат часн полета с публични методи за достъп (get and set)

В JSP файла трябва да се оняви JavaBeans  обекта с тага:

`<jsp:useBean id = "[Име на обекта който ще се използва в JSP файла]" class = "[Пълния път до класа който ще се използва]" scope= "page | request | session | application"/>`

Пример:

`<jsp:useBean id = "date" class = "java.util.Date" /> `

Достъп до  полетата на класа:
За добавяне на стойност:

`<jsp:setProperty name = "students" property = "firstName" value = "Zara"/>`

За извличане:

<jsp:getProperty name = "students" property = "firstName"/>

Пример:

`<jsp:useBean id = "students" scope="request" class = "com.tutorialspoint.StudentsBean"> `
    `<jsp:setProperty name = "students" property = "firstName" value = "Alf"/>`
`</jsp:useBean>`

`<p>Student First Name: `
    `<jsp:getProperty name = "students" property = "firstName"/>`
`</p>`

# Работа с XML

Java Architecture for XML Binding (JAXB) в софтуерна рамка за използване на XML в JAVA проекти.

JAXB прехвърля документа в Java обекти. Java обектите имат стуктурата на XML файла и съдържанието.

Зависимости:

`<dependency>`

    `<groupId>com.sun.xml.bind</groupId>`

    `<artifactId>jaxb-core</artifactId>`

    `<version>2.2.8-b01</version>`

`</dependency>`

`<dependency>`

    `<groupId>com.sun.xml.bind</groupId>`

    `<artifactId>jaxb-impl</artifactId>`

    `<version>2.2-promoted-b65</version>`

`</dependency>`

Необходимо е да се създаде JAXBContext преди да се прочете XML файл. Това е входна точка към JAXB API и осигурява методи за извършване на операциите.

Методът unmarshal() на JAXBContext извлича данните от XML файла и връща дърво със съдържанието на файла.

Класовете в JAVA описващи обектите в XML файле трябва да имплементират Serializable
и да им се довавят анотациите:
@XmlRootElement(name = "employee") - Името на елемента в XML файла
@XmlAccessorType(XmlAccessType.PROPERTY) - оказва как да се прочетат полетата от XML файла.

FIELD - Всяко не статично поле в класа автоматично ще бъде свързано с XML, освен ако не е анотирано с XmlTransient.
NONE - Нито едно от полетата или свойства няма да е обвързано с XML, освен ако не са специално обозначени.
PROPERTY - Всяка двойка getter / setter ще бъде автоматично свързана с XML, освен ако не е анотирано с XmlTransient.
PUBLIC_MEMBER - Всяка публична двойка getter / setter и всяко публично поле ще бъде автоматично свързана с XML, освен ако не е анотирана от XmlTransient.

Пример:

`File xmlFile = new File("employee.xml");`
 
`JAXBContext jaxbContext;`
`try`
`{`
    `jaxbContext = JAXBContext.newInstance(Employee.class);             `
 
    `Unmarshaller jaxbUnmarshaller = jaxbContext.createUnmarshaller();`

    `Employee employee = (Employee) jaxbUnmarshaller.unmarshal(xmlFile);`
`}`
`catch (JAXBException e)`
`{`
    `e.printStackTrace();`
`}`

`File xmlFile = new File("employee.xml");`

`JAXBContext jaxbContext;`
`try`
`{`

    jaxbContext = JAXBContext.newInstance(Employees.class);
    Marshaller jaxbMarshaller = jaxbContext.createMarshaller();
 
    jaxbMarshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, true);
     
    jaxbMarshaller.marshal(employees, xmlFile);
`}`
`catch (JAXBException e)`
`{`
    `e.printStackTrace();`
`}`

# Задача 1

Създаите JavaBeans класове описващи имот и колекция от имоти. Прочетете данните за имоти от XML файл и ги покажете в JSP страницата. Изпратете обекта към страницата през заявката request.setAttribute("име на обекта", променлива с данни); 

а) Създаите servlet и jsp за визуализиране на всички имоти

б) Създаите servlet и jsp за търсене на имот
           
// Препращане към JSP страницата, за показване на данните
           
`forward("page.jsp", request, response); `

#Задача 2

Допълнете задача 3 от https://github.com/theVelislavKolesnichenko/web-tricks/wiki/JSP
Като използвате XML файл за проверка на съществуващи потребители и довавяите новите потребители във файла. 