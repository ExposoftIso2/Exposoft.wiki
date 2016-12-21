##Refactoring

Hemos revisado todas las clases en busca de "bad smells", es decir, partes de código que no nos gustaban ni convencían y se podían rehacer de manera que el código quede de una manera más limpia, simple e intuitiva. 

Hemos creado una clase nueva "calculate" con los métodos amount y points:

###Clase Calculate

     package edu.uclm.esi.iso2.multas.domain;
     public class Calculate {
	private double speed;
	private double maxSpeed;
	private double lInf1;
	private double lInf2;
	private double lSup1;
	private double lSup2;
	
	public Calculate(double speed, double maxSpeed, double lInf1, double lInf2, double lSup1, double lSup2) {
		this.speed = speed;
		this.maxSpeed = maxSpeed;
		this.lInf1 = lInf1;
		this.lInf2 = lInf2;
		this.lSup1 = lSup1;
		this.lSup2 = lSup2;
	}
	public int amount(){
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
	
	public int points(){
		if(speed>=(lInf1+1) && speed<=lInf2)
			return 2;
		else if (speed>=(lInf2+1) && speed<=lSup1)
			return 4;
		else if (speed>=(lSup1+1))
			return 6;
		
		return 0;
	}
     }

Además, se han hecho modificaciones en los siguientes métodos de la clase Inquiry:

       private int calculatePoints(){
		Calculate c;
		if(maxSpeed%10!=0)
			return -1;
		else if(maxSpeed==30 || maxSpeed==40 || maxSpeed==50){
			c=new Calculate(speed, maxSpeed, maxSpeed+20, maxSpeed+30, maxSpeed+40, maxSpeed+50);
		}
		else{
			c=new Calculate(speed, maxSpeed, maxSpeed+30, maxSpeed+50, maxSpeed+60, maxSpeed+70);
		}
		return c.points();
	}

	private int calculateAmount(){
		Calculate c;
		if(maxSpeed%10!=0){
			return -1;
		}
		else if(maxSpeed==30 || maxSpeed==40 || maxSpeed==50){
			c=new Calculate(speed, maxSpeed, maxSpeed+20, maxSpeed+30, maxSpeed+40, maxSpeed+50);
		}
		else{
			c=new Calculate(speed, maxSpeed, maxSpeed+30, maxSpeed+50, maxSpeed+60, maxSpeed+70);
		}
		return c.amount();
	}

Para dejarlo de una manera más estructurada, hemos agrupado todos los if y además hemos creado una serie de métodos ya que las velocidades y las multas se rigen según unos patrones correlativos, lo que nos ha permitido crear un método genérico.

Estos nuevos fragmentos de código han superado con éxito los Casos de Prueba a los que sometimos al código original, por lo que hemos decido dar por buenas las modificaciones.