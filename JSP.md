# JavaServer Pages

JSP е сървърна технология за създаване на динамично уеб приложение. JSP осигурява функции за лесно създаване на потребителски изгледи. JSP страницата се състои от HTML код и предоставя опция за включване на Java код за динамично съдържание.

JSP тагове
1. JSP коментар

`<-- This is HTML Comment -->`

`<%-- This is JSP Comment--%>`

2. JSP Скриптлетени

Служи за поставите на java кода в JSP страницата. Скриптлетният таг започва с `<%` и завършва с `%>`

3. JSP изрази

Започва с `<%=` и завършва с `%>`
за изпечатване на текс със 

Скриптлетен таг: `<% out.print("Scriptlets Text"); %>`
таг за израз: `<%= "Expression Text" %>`

4. JSP Директиви

Започват със <%@и завършват с%>

5. JSP Декларация

Започват със <%!и завършват с %>.

Декларазция на променлива: <%! public static int count=0; %>

# Конфигурации

Деклариране на JSP в web.xml файла:

`<servlet>`

    `<servlet-name>Test</servlet-name>`

    `<jsp-file>/WEB-INF/test.jsp</jsp-file>`

`</servlet>`

Добавяне на променлива в JSP конфигурация

`<servlet>`

    `<servlet-name>Test</servlet-name>`

    `<jsp-file>/WEB-INF/test.jsp</jsp-file>`

    `<init-param>`

        `<param-name>test</param-name>`

        `<param-value>Test Value</param-value>`

    `</init-param>`

`</servlet>`


