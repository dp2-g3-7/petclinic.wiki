## Poniendo en valor las pruebas de rendimiento

Las pruebas de rendimiento pueden considerarse un buen primer paso para afrontar diferentes estrategias de optimización. Conocer dónde hay posibles puntos de mejora en nuestro código es primordial si queremos también optimizar recursos y tiempo empleado.

Gracias a las pruebas de rendimiento, pudimos tener una idea global de posibles problemas en la implementación de determinadas historias de usuario, por lo que nos ayudaron a repensar el código y volver a él. Todo esto puede llevarnos a perfilar la forma en la que se había ideado una funcionalidad y además sirve para adquirir experiencia sobre el desarrollo.

Sin embargo, ¿realmente qué estamos probando? Aunque se trate de una aproximación que nos deja a entrever bastantes puntos de mejora, las pruebas de rendimiento necesitan de escenarios de uso reales para ser 100% fiables. Sin un elevado ratio de éxito, no podemos asegurar que el rendimiento de nuestra aplicación es el correcto.

Aquí entran en juego funcionalidades que incorpora Gatling, de modo que podamos configurar un escenario de pruebas lo más real posible y ponerlo a funcionar, de manera concurrente, en un contexto de alta carga de trabajo y estrés para el sistema. Gracias a los "feeders", se introducen grandes lotes de datos que permiten que las peticiones puedan satisfacerse, tal como se espera que ocurra, para un determinado caso de uso de una historia de usuario.

Tras el lanzamiento de un script que se vale de esta funcionalidad, se puede observar cómo los datos que se obtienen de las pruebas de rendimiento comienzan a variar hacia un valor más fiable, capaz de reportar una información más veraz.

De este modo, tras el proceso de performance y profiling, decidimos utilizar esta técnica para repasar el rendimiento en dos historias de usuario implementadas: registrar medicamentos y registrar veterinarios.

## Preparando las pruebas con feeders

Para la realización de las pruebas de rendimiento con feeders se procedió del siguiente modo:

1. Documentación sobre el uso de la herramienta y sus funcionalidades para implementar las pruebas con feeders:
   1. [Feeders](https://gatling.io/docs/current/session/feeder)
   2. [Checks](https://gatling.io/docs/current/http/http_check)
2. Generar ficheros csv de datos con [Mockaroo](https://www.mockaroo.com/).
3. Modificación de los scripts RegistrarMedicamento y RegistrarVeterinario.