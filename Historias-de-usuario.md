**H01. Concertar una cita**
|Como cliente quiero solicitar citas para mi mascota en un determinado día para acudir a una consulta veterinaria.|
|-|
|+ El cliente selecciona una fecha en la que su mascota no tiene ninguna cita y un veterinario/a disponible no tiene más de 5 citas, para ser atendidos en la clínica.|
|- El cliente selecciona una fecha en la que su mascota ya tiene una cita y no puede solicitar la cita.|
|- El cliente selecciona a un veterinario que tiene 6 citas concertadas para ese día, por lo que no puede ser recibido por ese veterinario en esa fecha.|

**H02. Cancelar una cita**
|Como cliente quiero poder cancelar citas, hasta dos días antes de la fecha de la visita, que se hayan concertado para mi mascota en un determinado día para no asistir a ellas porque haya surgido un impedimento o ya no sea necesaria.|
|-|
|+ El cliente, antes de los dos días anteriores a la fecha, cancela la cita, por lo que hace saber a la clínica que no va a acudir a la clínica y libera la consulta para otro usuario.|
|- El cliente intenta cancelar la cita un día antes de que tenga lugar la visita, por lo que no se le permite.|

**H03. Cambiar la fecha de una cita**
|Como cliente quiero poder cambiar las fechas de mis citas concertadas, hasta dos días antes de la fecha de la visita, para reaccionar a cualquier imprevisto.|
|-|
|+ El cliente, con más de dos días de antelación y habiendo disponibilidad, cambia el día de la cita, por lo que hace saber a la clínica que va a acudir en otra fecha y libera esa fecha para otro usuario.|
|- El cliente trata de adelantar o atrasar la fecha de una cita a un día sin disponibilidad, por lo que no puede cambiar la fecha.|
|- El cliente trata de atrasar la fecha de la cita cuando quedan menos de dos días para la visita, por lo que no puede modificar la fecha y debe de asistir el día anteriormente determinado.|

**H04. Listar los tratamientos de mi mascota**
|Como cliente quiero poder visualizar una lista ordenada por fecha de prescripción de los tratamientos médicos de mi mascota y sus respectivos medicamentos para llevar un control sobre estos y tener conocimiento del historial clínico de mi mascota.|
|-|
|+ El cliente consulta los tratamientos de una de sus mascotas y obtiene un listado ordenado por fechas (de la más reciente a la más antigua) de los tratamientos activos, y un listado de los tratamientos finalizados.|
|- El cliente trata de consultar los tratamientos de una mascota de otro dueño a través de la url, por lo que no puede visualizar el listado.|

**H05. Añadir medicamentos al sistema**
|Como auxiliar de clínica quiero registrar medicamentos en el sistema para que puedan asignarse a los distintos tratamientos que se apliquen.|
|-|
|+ El auxiliar de clínica intenta registrar un medicamento con todos los campos rellenos (nombre, código que no existe en el sistema, fecha de vencimiento y descripción) y el sistema permite el registro. La lista de medicamentos se amplia.|
|- El auxiliar de clínica intenta registrar un medicamento con nombre duplicado y el sistema no permite el registro.|
|- El auxiliar de clínica intenta registrar un medicamento con un código no válido y el sistema no permite el registro.|

**H06. Registro de nuevo tipo mascota**
|Como auxiliar de clínica quiero registrar nuevos tipos de mascotas para que el sistema pueda almacenar un mayor número de especies animales.|
|-|
|+ El auxiliar de clínica registra un nuevo tipo de mascota no repetido ni en blanco y el sistema lo añade al listado de tipos de mascotas disponibles.|
|- El auxiliar de clínica registra un nuevo tipo de mascota en blanco y el sistema rechaza la petición.|
|- El auxiliar de clínica registra un nuevo tipo de mascota duplicado y el sistema rechaza la petición.|

**H07. Solicitud de estancias de guardería**
|Como cliente quiero pedir estancias de guardería para mis mascotas durante un periodo de tiempo para que sea atendida.|
|-|
|+ El cliente solicita un periodo de tiempo futuro y disponible y se registra la petición de guardería.|
|- El cliente solicita un periodo de tiempo futuro, pero no disponible, y el sistema rechaza la petición de guardería.|

**H08. Cancelación de solicitud de estancias de guardería**
|Como cliente quiero poder cancelar las estancias de guardería de mis mascotas para notificar que no se van a realizar las reservas.|
|-|
|+ El cliente cancela una solicitud y el sistema lo permite y elimina la reserva.|
|- Se intenta cancelar una solicitud ya confirmada por el auxiliar de clínica y el sistema rechaza la cancelación.|

**H09. Añadir banners publicitarios**
|Como auxiliar de clínica quiero poder añadir banners publicitarios en la aplicación para obtener mayores beneficios.|
|-|
|+ El auxiliar de clínica intenta añadir un banner publicitario insertando todos los campos necesarios y el banner se añade correctamente.|
|- El auxiliar de clínica intenta añadir un banner publicitario sin especificar la url de la imagen y el sistema no se lo permite.|
|- El auxiliar de clínica intenta añadir un banner publicitario sin especificar la url de la empresa con la que se colabora y el sistema no se lo permite.|

**H10. Eliminar banners publicitarios**
|Como auxiliar de clínica quiero poder eliminar banners publicitarios del sistema para finalizar la colaboración con una empresa.|
|-|
|+ El auxiliar de clínica solicita eliminar un banner publicitario y el banner se elimina correctamente.|
|- El auxiliar de clínica trata de eliminar un banner que no ha expirado (la fecha de fin de colaboración es posterior a la actual), por lo que no puede borrarlo.|

**H11. Añadir nuevo veterinario**
|Como auxiliar de clínica quiero poder añadir un nuevo veterinario en el sistema para poder ampliar la plantilla de trabajadores en caso de que fuese necesario.|
|-|
|+ El auxiliar de clínica intenta añadir un nuevo veterinario insertando todos los campos necesarios y el veterinario se añade correctamente.|
|- El auxiliar de clínica intenta añadir un nuevo veterinario dejando algún campo vacío sin contar la especialización y el sistema rechaza la creación.|
|- El auxiliar de clínica intenta añadir un nuevo veterinario con un número de teléfono no válido, un nombre de usuario duplicado o una contraseña no válida y el sistema rechaza la creación.|

**H12. Editar veterinario**
|Como auxiliar de clínica quiero poder editar un veterinario en el sistema para poder cambiar su especialización en caso de que fuese necesario.|
|-|
|+ El auxiliar de clínica intenta editar un veterinario insertando todos los campos necesarios y el veterinario se actualiza correctamente.|
|- El auxiliar de clínica intenta editar un veterinario dejando algún campo vacío sin contar la especialización y el sistema rechaza la edición.|
|- El auxiliar de clínica intenta editar un nuevo veterinario con un número de teléfono no válido, un nombre de usuario duplicado o una contraseña no válida y el sistema rechaza la edición.|

**H13. Actualizar los datos de perfil de usuario**
|Como cliente quiero poder editar los datos de mi perfil de usuario para solucionar posibles errores o actualizarlo.|
|-|
|+ El cliente introduce una nueva dirección y la actualización se completa.|
|- El cliente introduce una contraseña incorrecta por lo que la actualización no se completa.|

**H14. Añadir tratamientos médicos a una mascota**
|Como veterinario quiero añadir tratamientos médicos a una mascota para curar sus dolencias o problemas de salud.|
|-|
|+ El veterinario intenta añadir un tratamiento médico con todos los campos rellenos y el sistema permite el registro.|
|+ El veterinario intenta añadir un tratamiento médico con todos los campos rellenos excepto los medicamentos y el sistema permite el registro.|
|- El veterinario intenta añadir un tratamiento médico sin especificar una descripción y el sistema no permite el registro.|

**H15. Añadir pruebas médicas al sistema**
|Como auxiliar de clínica quiero registrar pruebas médicas para que puedan ser asignadas a la visita de una mascota.|
|-|
|+ El auxiliar de clínica intenta registrar una prueba con todos los campos rellenos y el sistema permite el registro.|
|- El auxiliar de clínica intenta registrar una prueba médica sin especificar el coste y el sistema no permite el registro.|

**H16. Edición de solicitud de estancias de guardería**
|Como cliente quiero poder modificar las estancias de guardería de las mascotas para que pueda darlas por finalizadas antes de lo previsto o ampliarlas.|
|-|
|+ Se edita el periodo de tiempo de la solicitud por un nuevo periodo de tiempo futuro y disponible y el sistema registra los cambios.|
|- Se intenta editar una solicitud ya confirmada por el auxiliar de clínica y el sistema rechaza la edición.|
|- Se edita el periodo de tiempo de la solicitud por un nuevo periodo de tiempo futuro, pero no disponible, y el sistema rechaza los cambios.|
|- Se edita el periodo de tiempo de la solicitud por un nuevo periodo de tiempo pasado y el sistema rechaza los cambios.|

**H17. Confirmar o cancelar una estancia**
|Como auxiliar de clínica quiero poder confirmar o cancelar una solicitud de estancia de mascota realizada por el cliente para mantener un control de las mascotas que permanecen en las instalaciones.|
|-|
|+ El auxiliar selecciona una estancia con estado pendiente en el listado de estancias y la confirma, apareciendo el nuevo estado en la lista.|
|+ El auxiliar selecciona una estancia con estado pendiente en el listado de estancias y la rechaza, apareciendo el nuevo estado en la lista.|
|- El auxiliar de clínica visita la página de edición de estado de una estancia ya confirmada y trata de rechazarla, por lo que aparece un error.|

**H18. Actualizar los datos de un medicamento**
|Como auxiliar de clínica quiero poder editar los datos de un medicamento para solucionar posibles errores o actualizar dicho objeto.|
|-|
|+ El auxiliar de clínica indica una nueva fecha de vencimiento posterior a la actual y la actualización se completa.|
|- El auxiliar de clínica indica una nueva fecha de vencimiento anterior a la actual y la actualización no se completa.|

**H19. Actualizar los tipos de mascota**
|Como auxiliar de clínica quiero poder editar los datos de un tipo de mascota para solucionar posibles errores o actualizar dicho objeto.|
|-|
|+ El auxiliar de clínica indica una nueva tasa, con un número positivo, y la actualización se completa.|
|- El auxiliar de clínica indica un nombre que ya existe en el sistema por lo que la actualización no se completa.|

**H20. Actualizar las pruebas médicas**
|Como auxiliar de clínica quiero poder editar los datos de una prueba médica para solucionar posibles errores o actualizar dicho objeto.|
|-|
|+ El auxiliar de clínica indica una nueva descripción para la prueba y la actualización se completa.|
|- El auxiliar de clínica indica un nombre que ya existe en el sistema por lo que la actualización no se completa.|

**H21. Aceptar o rechazar un registro de mascota**
|Como auxiliar de clínica quiero poder aceptar o rechazar una solicitud de registro de mascota que ha realizado un cliente para poder controlar el número de mascotas con acceso a la clínica.|
|-|
|+ El auxiliar de clínica acepta la solicitud del registro de mascota y se ingresa como válida en el sistema.|
|- El auxiliar de clínica rechaza una solicitud del registro de una mascota pero no ingresa justificación, produciendo un error.|

**H22. Actualizar los datos de una visita**
|Como veterinario quiero poder editar los datos de una visita para solucionar posibles errores o actualizarla.|
|-|
|+ El veterinario indica una nueva descripción de la visita y la actualización se completa.|
|- El veterinario edita las pruebas médicas aplicadas, pero elimina la descripción, por lo que la visita no se actualiza.|

**H23. Actualizar el tratamiento de una mascota**
|Como veterinario quiero poder editar la información de un tratamiento y que quede constancia de todos los cambios que va sufriendo en un historial de cambios.|
|-|
|+ El veterinario edita un tratamiento y se genera un nuevo registro en el histórico de cambios de dicho tratamiento.|
|- El veterinario no realiza cambios en el formulario de edición y no se registra entrada en el histórico de cambios.|

**H24. Eliminar registros del historial de cambios de tratamientos de una mascota**
|Como veterinario quiero poder eliminar entradas erróneas del historial de cambios de un tratamiento de una mascota.|
|-|
|+ El veterinario consulta el tratamiento y su historial de cambios y elimina una entrada de dicho historial.|
|- El veterinario consulta el historial y trata de eliminar la última entrada por lo que el sistema se lo impide.|

**H25. Solicitar el registro de una nueva mascota**
|Como cliente quiero poder realizar una solicitud de registro de mascota para que pueda gozar de los servicios de la clínica.|
|-|
|+ El cliente introduce los datos correctos de una mascota que no existe en el sistema y se registra la solicitud.|
|- El cliente introduce una fecha de nacimiento futura por lo que no se registra la solicitud.|

**H26. Dar de baja a una mascota**
|Como cliente quiero poder dar de baja a una de mis mascotas para que la clínica deje de darle servicio o porque haya pasado a mejor vida.|
|-|
|+ El cliente trata de dar de baja a una mascota que ya estaba aceptada por el sistema, por lo que deja de aparecer en la aplicación.|
|- El cliente trata de dar de baja a una mascota que todavía no había sido aceptada en la clínica por lo que no se permite la baja.|

**H27. Buscar mascotas para adoptar**
|Como cliente quiero buscar animales sin dueño para adoptarlos y darles una vida mejor.|
|-|
|+ El cliente selecciona el tipo, tamaño y género de un animal y se devuelve un listado de varios animales para adoptarlos, con foto y descripción.|

**H28. Solicitar adopción de mascota**
|Como cliente quiero solicitar la adopción de una mascota en adopción.|
|-|
|+ El cliente accede al perfil de una mascota desde los resultados del buscador de adopción y solicita la adopción de la misma, quedando esta como pendiente de aprobación.|

**H29. Añadir una visita**
|Como veterinario quiero registrar la visita que tiene lugar tras pedir una cita en la que se incluye una descripción del encuentro y se añaden las pruebas médicas aplicadas a la mascota para que la clínica y el dueño tengan información sobre ella.|
|-|
|+ El veterinario introduce una descripción y las pruebas médicas aplicadas (si hubieran) y la visita se registra para el día de la cita.|
|- El veterinario introduce las pruebas médicas aplicadas, pero no una descripción, por lo que la visita no se registra.|