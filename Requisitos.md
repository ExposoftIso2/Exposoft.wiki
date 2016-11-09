# Especificación Requisitos de Usuario
## Radar
### -Simulación del funcionamiento del radar:
Se debe implementar el funcionamiento típico de un radar, es decir, tomar matrículas y enviar los datos al servidor de BBDD en caso de que se produzca una infracción de velocidad. Por otro lado el gestor de sanciones debe interpretar los datos que recibe.
### -Encender y apagar el radar: 
Mediante una interfaz, el usuario debe poder encender y apagar el radar.
## Sistema de gestión de sanciones
### -Apertura de expediente:  
Que ejecuta el Radar (el Radar es un sistema externo) que envía a nuestro sistema la matrícula del vehículo, la velocidad a la que circula, la velocidad máxima permitida y la localización del radar. Al abrir un expediente, el sistema busca al propietario del vehículo.
### -Sanción del conductor de un expediente: 
Determinado, que genera una sanción que se asocia a un conductor. Para ello, el usuario de la aplicación debe identificar al conductor. Cuando se crea la sanción, se calcula el importe que debe pagar en función del exceso de velocidad cometido y, también, los puntos que se le deben restar al conductor.
### -Pago de sanción:  
Que marca en la base de datos que la sanción ha sido pagada y que, en su caso, resta los puntos que correspondan al conductor.
### -Cambio de propietario de vehículo: 
El usuario debe poder cambiar el propietario de un vehículo mediante la interfaz
## Interfaz
### Proporcionar una interfaz a las funcionalidades del Sistema de gestión de sanciones