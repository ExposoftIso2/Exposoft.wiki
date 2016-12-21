### Multas
En este apartado vamos a comentar el testing y que errores hemos encontrado en el módulo de multas.    

    @Test
    public void test() {
        Manager m = Manager.get();
        int idInquiry = m.openInquiry("0000", 200, "Ciudad Real", 120);
        GeneralDao <Inquiry>dao = new GeneralDao<>();
        Inquiry i=dao.findById(Inquiry.class, idInquiry);
        assertNotNull(i);
        Sanction s= m.identifyDriver(idInquiry, "5000000");
        DriverDao dDao = new DriverDao();
        Driver driver = dDao.findByDni("5000000");
        m.pay(s.getId());
        assertTrue(driver.getPoints()==12);
    }

Comenzamos con ese fragmento de código para hacer un test inicial (comprobar que la base de datos funciona correctamente).
Como vemos, este caso de prueba crea un Inquiry que simula ir a 200 en una zona de 120, y si nos fijamos en la tabla de puntos/importe, ir a esa velocidad supone 6 puntos al conductor, mientras que el assertTrue que hacemos supone que no restamos nada. Con esto hemos encontrado el primer fallo (puesto que el caso de prueba está mal diseñado y se superaba).
Esto se soluciona a la hora de pagar, que se le resten los puntos correspondientes al Driver, a parte hemos sobreescrito la clase pasándole directamente la Sanction en lugar de el idSanction (para ahorrarnos la búsqueda que por algún motivo daba error).


	public void pay(Sanction sanction){
		GeneralDao<Sanction> dao=new GeneralDao<>();
		sanction.pay();
		dao.update(sanction);
		//cuando pagamos, faltaba por añadir el tener que restar puntos al conductor
		int points=sanction.getPoints();		
		if(points>0){
			String dni=sanction.getSanctionHolder().getDni();
			DriverDao driverDao=new DriverDao();
			Driver driver=driverDao.findByDni(dni);
			driver.setPoints(driver.getPoints()-points);
			driverDao.update(driver);
		}
	}



A partir de ahora todos nuestros casos de prueba que hemos ido desarrollando han sido de la siguiente forma:


    @Test
    public void test181_120() {
    	Manager m = Manager.get();
    	int idInquiry = m.openInquiry("0000", 181, "Ciudad Real", 120);
    	GeneralDao <Inquiry>dao = new GeneralDao<>();
    	Inquiry i=dao.findById(Inquiry.class, idInquiry);
    	assertNotNull(i);
    	Sanction s= m.identifyDriver(idInquiry, "5000000");
    	assertTrue(s.getAmount()==500);
    	assertTrue(s.getPoints()==6);
        DriverDao dDao = new DriverDao();
    	Driver driver = dDao.findByDni("5000000");
    	int puntos_antes=driver.getPoints();
    	m.pay(s);
    	Driver driverActualizado = dDao.findByDni("5000000");
    	assertNotNull(s.getDateOfPayment());
    	assertTrue(driverActualizado.getPoints()==(puntos_antes-6));
    }


El criterio de nomenclatura es testVELOCIDAD_LIMITE(). Todos son similares, cambiando los parámetros de la Inquiry y el oráculo (puesto que no todos acaban igual).
Hemos realizado para la tabla de velocidades 100 casos de prueba (los correspondientes a todos los valores límite, por ejemplo, para un límite de 120km/h hemos probado el ir a 120, 121, 150, 151, 170, 171, 180, 181, 190, 191.
Haciendo esto hemos encontrado otro error, no se consideraba de forma correcta el ir a una velocidad inferior al límite (circular correctamente) a la hora de calcular el importe, lo hemos solucionado añadiendo la siguiente parte de código a la función que calcula importes.

> if(speed <=maxSpeed)
           return 0;


Otro error que hemos encontrado es que en ningún momento se considera a la hora de calcular los puntos y el importe el límite de velocidad 50, eso lo hemos solucionado añadiendo los siguientes fragmentos de código.

> if (maxSpeed==50) {
			if(speed<=maxSpeed)
				return 0;
			else if (speed>=51 && speed<=70)
				return 100;
			else if (speed>=71 && speed<=80)
				return 300;
			else if (speed>=81 && speed<=90)
				return 400;
			else if (speed>=91 && speed<=100)
				return 500;
			else
				return 600;


 > if (maxSpeed==50) {
			if (speed<=70)
				return 0;
			else if (speed>=71 && speed<=80)
				return 2;
			else if (speed>=81 && speed<=90)
				return 4;
			else if (speed>=91)
				return 6;


Por último, con estos casos de prueba, el último error que hemos encontrado es que cuando, con un límite de velocidad de 30km/h vamos a más de 81km/h, el importe esperado era 600 pero el que se generaba era 6, simplemente hemos buscado dónde se calculaba y hemos cambiado el 6 por el 600

Por último para conseguir un nivel de cobertura adecuado hemos realizado casos de prueba en los que se recorre todos los constructores de las clases, sus métodos hashcode() y algunos de sus métodos get() y set(). Son los siguientes

  @Test
    public void testVehicleEquals(){
    	Vehicle vehicle1=new Vehicle("1996");
    	assertNotNull(vehicle1);
    	assertNotNull(vehicle1.getLicense());
    	Vehicle vehicle2=new Vehicle("1997");
    	assertFalse(vehicle1.equals(vehicle2));
    	vehicle2.setLicense("1996");
    	assertNotNull(vehicle2.getLicense());
    	assertTrue(vehicle1.equals(vehicle2));
    	assertTrue(vehicle1.equals(vehicle1));
    	assertFalse(vehicle1.equals(null));
    	assertFalse(vehicle1.equals(2));
    }
    @Test
    public void testSanctionEquals(){
    	Sanction sanction1=new Sanction();
    	sanction1.setId(1996);
    	assertNotNull(sanction1);
    	assertNotNull(sanction1.getId());
    	assertNotNull(sanction1.getDateOfReception());
    	Sanction sanction2=new Sanction();
    	sanction2.setId(1997);
    	assertFalse(sanction1.equals(sanction2));
    	sanction2.setId(1996);
    	assertTrue(sanction1.equals(sanction2));
    	assertTrue(sanction1.equals(sanction1));
    	assertFalse(sanction1.equals(null));
    	assertFalse(sanction1.equals(2));
    
    }
    @Test
    public void testSanctionHolderEquals(){
    	SanctionHolder holder=new Driver();
    	holder.setDni("DNI");
    	holder.setName("NOMBRE");
    	holder.setLastName("APELLIDOS");
    	holder.setFullAddress("DIRECCION");
    	holder.setId(1996);
    	assertNotNull(holder.getDni());
    	assertNotNull(holder.getName());
    	assertNotNull(holder.getLastName());
    	assertNotNull(holder.getFullAddress());
    	assertNotNull(holder.getId());
    	
    	SanctionHolder holder2=new Driver("DNI2", "NOMBRE", "APELLIDOS", "DIRECCION");
    	assertNotNull(holder2);
    	
    	assertFalse(holder.equals(holder2));
    	
    	holder2.setDni("DNI");
    	assertTrue(holder.equals(holder2));
    	assertTrue(holder.equals(holder));
    	assertFalse(holder.equals(null));
    	assertFalse(holder.equals(2));
    }
    @Test
    public void testHashCodes(){
    	Sanction sanction=new Sanction();
    	assertNotNull(sanction);
    	int hashCodeSanction=sanction.hashCode();
    	assertNotNull(hashCodeSanction);
    	
    	Vehicle vehicle=new Vehicle();
    	assertNotNull(vehicle);
    	int hashCodeVehicle=vehicle.hashCode();
    	assertNotNull(hashCodeVehicle);
    	
    	SanctionHolder holder= new Driver("DNI", "NOMBRE", "APELLIDOS", "DIRECCION");
    	assertNotNull(holder);
    	int hashCodeHolder=holder.hashCode();
    	assertNotNull(hashCodeHolder);
    	
    }
    @Test
    public void testLimitError(){
    	Manager m = Manager.get();
    	int idInquiry = m.openInquiry("0000", 30, "Ciudad Real", 66);
    	GeneralDao <Inquiry>dao = new GeneralDao<>();
    	Inquiry i=dao.findById(Inquiry.class, idInquiry);
    	//comprobacion de que se genera la inquiry
    	assertNotNull(i);
    	Sanction s= m.identifyDriver(idInquiry, "5000000");

    	//comprobacion sancion correcta
    	System.out.println(s.getAmount());
    	assertTrue(s.getPoints()==-1);
    }