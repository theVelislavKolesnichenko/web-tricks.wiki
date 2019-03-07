# XML DOM, Java script

1. Четене на XML файл:

> function read() {
>     var xhttp = new XMLHttpRequest();
>     xhttp.open("GET", "estate.xml", true);
>     xhttp.send();
>     return xhttp;
> }

2. Извличане на възлите от XML филе:

> function print(xml) {
>     var txt = '';
>     var xmlDoc = xml.responseXML;
>     var x = xmlDoc.documentElement.childNodes;
>
>     for (i = 0; i < x.length ;i++) {
>         var y = x[i].childNodes
>         for (j = 0; j < y.length ;j++) {
>             txt += y[j].nodeName + ": " + y[j].childNodes[0].nodeValue + "<br>";   
>         }
>     }
>     return txt;
> }

3. Добавяне на данни в XML филе:

> function add(xmlDoc) {
>     
>     var newNode = xmlDoc.createElement("estate"); //Създаване на нов елемент
>     var subElement1 = xmlDoc.createElement("title");
>     subElement1.appendChild(xmlDoc.createCDATASection("Special Offer & Book Sale")); //текст в елемент
>     
>     var subElement2 = xmlDoc.createElement("postcode");
>     subElement2.appendChild(xmlDoc.createCDATASection("9002"));
>     
>     var subElement3 = xmlDoc.createElement("city");
>     subElement3.appendChild(xmlDoc.createCDATASection("Varna"));
>     
>     newNode.appendChild(subElement1);//добавяне на под елемент
>     newNode.appendChild(subElement2);
>     newNode.appendChild(subElement3);
>
>     var x = xmlDoc.documentElement;
>     var y = xmlDoc.getElementsByTagName("estate");
>     x.insertBefore(newNode, y[3]);//добавяне на елемент преди друг
> }
