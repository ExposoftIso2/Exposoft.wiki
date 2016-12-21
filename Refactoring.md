##Refactoring

Hemos revisado todas las clases en busca de "bad smells", es decir, partes de código que no nos gustaban ni convencían y se podían rehacer de manera que el código quede de una manera más limpia, simple e intuitiva. 

Hemos encontrado dos, situados en la clase Inquiry, uno de ellos ha sido el amount, y otro...

Para dejarlo de una manera más estructurada, hemos agrupado todos los if y además hemos creado una serie de métodos ya que las velocidades y las multas se rigen según unos patrones correlativos, lo que nos ha permitido crear un método genérico.