Para realizar nuestra especificación del versionado nos hemos basado en la especificación del Versionamiento Semántico (Semantic Versioning). Para nuestro proyecto el versionado seguirá las siguientes reglas:

   -Un número de versión tiene que tener la forma X.Y.Z donde X, Y, y Z son enteros no negativos. X será considerada como la versión “major”, Y será la versión “minor”, y Z la versión “patch”.

   -La versión major se debe incrementar cuando el software sufra un cambio por la inclusión de una nueva funcionalidad para el sistema y esta requiera de una planificación específica para ello porque no es compatible con la versión anterior y deben introducirse grandes cambios. Esta se incrementará de uno en uno.

   -La versión minor se debe incrementar solo cuando se añadan nuevos métodos al software que implementen alguna             funcionalidad que estuviera planificada en el proyecto. Esta se incrementará en tanto como nuevos métodos se hayan  añadido.

   -La versión patch se debe incrementar cada vez que, en la etapa de testing modifiquemos un método debido a que se ha encontrado un error en él. Esta se incrementará en tanto como métodos se hayan modificado.

   -Para las versiones pre-release se añadirán dos sufijos que corresponderán al minor y al path de esa versión. Por ejemplo alpha-2.3

   -La versión inicial del sistema es la 1.0.0 y corresponde a todas las clases y métodos que nos fueron entregados.