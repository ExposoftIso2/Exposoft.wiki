Para realizar los casos de prueba, nos hemos centrado en la tabla de sanciones que impone la DGT:

![Tabla de sanciones](La imagen se puede encontrar en el enunciado de la práctica)

([Enlace](https://drive.google.com/open?id=0BycbTIK7GFuQMnlvMW5iX0N4Q28))

Con la tabla en la mano, hemos cogido cada una de las columnas, 30, 40... hasta 120, y por cada una de éstas hemos realizado un casos de prueba que revise que todas las sanciones tanto económicas como a nivel de puntos se aplican correctamente.

Hemos cogido los valores límite y un valor intermedio representativo de la clase de equivalencia, así que por columna nos salen 14 casos, por 10 que tenemos, 140.

Además, para ampliar la cobertura, hemos realizado test para la clase vehículos, donde se crea, se mira que no sea nulo, cambiamos la matrícula y se verifica que el método equals funciona correctamente.

Otro que hemos realizado es muy similar al anterior pero aplicado a la clase sanciones, al igual que para la clase SanctionHolder pero añadiendo pruebas como los getter y los setter, dado que hay una gran cantidad de ellos.

Luego, verificamos el funcionamiento de HashCode, un método que da un identificador para la tabla hash.

Por último, comprobado que podemos realizar consultas basadas en el ID de la sanción.