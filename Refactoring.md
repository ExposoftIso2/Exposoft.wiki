##Refactoring

Hemos revisado todas las clases en busca de "bad smells", es decir, partes de código que no nos gustaban ni convencían y se podían rehacer de manera que el código quede de una manera más limpia, simple e intuitiva. 

Hemos dejado la clase con los siguientes métodos:

###Método points

     private int points(int lInf1, int lSup1, int lSup2){
		if(speed>=lInf1 && speed<=lSup1)
			return 2;
		else if (speed>=(lSup1+1) && speed<=lSup2)
			return 4;
		else if (speed>=(lSup2+1))
			return 6;
		
		return 0;
	}


###Método Amount

     private int amount(int lInf1, int lInf2, int lSup1, int lSup2){
		if (speed<=maxSpeed)
			return 0;
		else if (speed>=(maxSpeed+1) && speed<=lInf1)
			return 100;
		else if (speed>=(lInf1+1) && speed<=lInf2)
			return 300;
		else if (speed>=(lInf2+1) && speed<=lSup1)
			return 400;
		else if (speed>=(lSup1+1) && speed<=lSup2)
			return 500;
		else if (speed>=(lSup2+1))
			return 600;
		return -1;
	}

###Método calculateAmount

     private int calculateAmount() {
		if (maxSpeed==30) {
			return amount(50, 60, 70, 80);
		} else if (maxSpeed==40) {
			return amount(60, 70, 80, 90);
		} else if (maxSpeed==50) {
			return amount(70, 80, 90, 100);
		} else if (maxSpeed==60) {
			return amount(90, 110, 120, 130);
		} else if (maxSpeed==70) {
			return amount(100, 120, 130, 140);
		} else if (maxSpeed==80) {
			return amount(110, 130, 140, 150);
		} else if (maxSpeed==90) {
			return amount(120, 140, 150, 160);
		} else if (maxSpeed==100) {
			return amount(130, 150, 160, 170);
		} else if (maxSpeed==110) {
			return amount(140, 160, 170, 180);
		} else if (maxSpeed==120) {
			return amount(150, 170, 180, 190);
		}
		return 0;
	}

Para dejarlo de una manera más estructurada, hemos agrupado todos los if y además hemos creado una serie de métodos ya que las velocidades y las multas se rigen según unos patrones correlativos, lo que nos ha permitido crear un método genérico.

Estos nuevos fragmentos de código han superado con éxito los Casos de Prueba a los que sometimos al código original, por lo que hemos decido dar por buenas las modificaciones.