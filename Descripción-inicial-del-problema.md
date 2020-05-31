## Descripción de la aplicación

El sistema de información web consiste en una aplicación para gestionar una clínica veterinaria. Entre sus principales funcionalidades destacan la gestión de citas para consulta, los historiales de tratamientos para las mascotas, el control de estancias en el servicio de guardería y la facturación de los servicios prestados.

Por lo general, el sistema cuenta con diferentes tipos de usuarios, como veterinarios, auxiliares de clínica (administradores del sistema) y clientes.

## Entidades

- **Cita:** Reserva online realizada por el cliente para su mascota en el periodo de disponibilidad del veterinario para acordar una visita a la clínica en una fecha determinada.
- **Tratamiento:** Medio que se emplea para curar a una mascota, el cual comprende un grupo de medicamentos y una descripción de su modo de aplicación.
- **Medicamento:** Sustancia que sirve para curar o prevenir una enfermedad, para reducir sus efectos o para aliviar un dolor físico.
- **Estancia:** Periodo de tiempo que la mascota de un cliente permanece en el hotel de PetClinic.
- **Factura:** Informe en la que se detallan los servicios recibidos y su importe, y que se entrega al cliente para que la pague.
- **Banner:** Espacio publicitario, situado en la página principal de la web en la que se presentarán anuncios en línea. 
- **Prueba:** Procedimiento llevado a cabo a una mascota por parte del veterinario en una visita para realizar un diagnóstico. 
- **Auxiliar:** Se encarga de la gestión y administración de la clínica. Cumple el rol de administrador dentro de la aplicación.

## Historias de usuario

**1. Concertar una cita**
|Como cliente quiero solicitar citas para mi mascota en un determinado día para acudir a una consulta veterinaria.|
|-|
|+ El cliente selecciona una fecha y un veterinario/a disponible y él/ella acude a la clínica con su mascota para ser atendido dicho día.|
|- El cliente selecciona un veterinario que tiene 6 citas concertadas para ese día, por lo que no puede ser recibido por ese veterinario en esa fecha.|

**2. Cancelar una cita**
|Como cliente quiero poder cancelar citas, hasta dos días antes de la fecha de la visita, que se hayan concertado para mi mascota en un determinado día para no asistir a ellas porque haya surgido un impedimento o ya no sea necesaria.|
|-|
|+ El cliente, antes de los dos días anteriores a la fecha, cancela la cita, por lo que hace saber a la clínica que no va a acudir a la clínica y libera la consulta para otro usuario.|
|- El cliente intenta cancelar la cita un día antes de que tenga lugar la visita, por lo que no se le permite y debe abonar la factura.|

**3. Cambiar la fecha de una cita**
|Como cliente quiero poder cambiar las fechas de mis citas concertadas, hasta dos días antes de la fecha de la visita, para reaccionar a cualquier imprevisto.|
|-|
|+ El cliente, con más de dos días de antelación y habiendo disponibilidad, cambia el día de la cita, por lo que hace saber a la clínica que va a acudir en otra fecha y libera esa fecha para otro usuario.|
|- El cliente trata de adelantar o atrasar la fecha de una cita a un día sin disponibilidad, por lo que no puede cambiar la fecha.|
|- El cliente trata de atrasar la fecha de la cita cuando quedan menos de dos días para la visita, por lo que no puede modificar la fecha y debe de asistir el día anteriormente determinado.|

**4. Añadir tratamientos médicos a una mascota**
|Como veterinario quiero añadir tratamientos médicos a una mascota para curar sus dolencias o problemas de salud.|
|-|
|+ El veterinario intenta añadir un tratamiento médico con todos los campos rellenos y el sistema permite el registro.|
|+ El veterinario intenta añadir un tratamiento médico con todos los campos rellenos excepto los medicamentos y el sistema permite el registro.|
|- El veterinario intenta añadir un tratamiento médico sin especificar una descripción y el sistema no permite el registro.|

**5. Listar los tratamientos de mi mascota**
|Como cliente quiero poder visualizar una lista ordenada por fecha de prescripción de los tratamientos médicos de mi mascota y sus respectivos medicamentos para llevar un control sobre estos y tener conocimiento del historial clínico de mi mascota.|
|-|
|+ El cliente consulta los tratamientos de una de sus mascotas y obtiene un listado ordenado por fechas (de la más reciente a la más antigua) de los tratamientos activos, y un listado de los tratamientos finalizados.|
|- El cliente trata de consultar los tratamientos de una mascota de otro dueño a través de la url, por lo que no puede visualizar el listado.|

**6. Añadir medicamentos al sistema**
|Como auxiliar de clínica quiero registrar medicamentos en el sistema para que puedan asignarse a los distintos tratamientos que se apliquen.|
|-|
|+ El auxiliar de clínica intenta registrar un medicamento con todos los campos rellenos y el sistema permite el registro.|
|- El auxiliar de clínica intenta registrar un medicamento con nombre duplicado y el sistema no permite el registro.|
|- El auxiliar de clínica intenta registrar un medicamento con un código no válido y el sistema no permite el registro.|

**7. Añadir pruebas médicas al sistema**
|Como auxiliar de clínica quiero registrar pruebas médicas para que puedan ser asignadas a la visita de una mascota.|
|-|
|+ El auxiliar de clínica intenta registrar una prueba con todos los campos rellenos y el sistema permite el registro.|
|- El auxiliar de clínica intenta registrar una prueba médica sin especificar el coste y el sistema no permite el registro.|

**8. Historial de visitas de mascota**
|Como veterinario quiero obtener el historial de visitas, pruebas realizadas, tratamientos y medicinas que se han aplicado a una mascota durante el último año y poder filtrar por periodo de tiempo.|
|-|
|+ El veterinario accede al historial de una mascota sin filtrar y obtiene la información relacionada con las visitas del último año.|
|+ El veterinario accede al historial de una mascota y filtra por un periodo de fechas pasado y obtiene la información relacionada con las visitas realizadas dentro de ese periodo.|
|- El veterinario accede al historial de una mascota y filtra por un periodo de fechas futura y no obtiene información alguna.|

**9. Registro nuevo tipo mascota**
|Como auxiliar de clínica quiero registrar nuevos tipos de mascotas para que el sistema pueda almacenar un mayor número de especies animales.|
|-|
|+ El auxiliar de clínica registra un nuevo tipo de mascota no repetido ni en blanco y el sistema lo añade al listado de tipos de mascotas disponibles.|
|- El auxiliar de clínica registra un nuevo tipo de mascota en blanco y el sistema rechaza la petición.|
|- El auxiliar de clínica registra un nuevo tipo de mascota duplicado y el sistema rechaza la petición.|

**10. Solicitud de estancias de guardería**
|Como cliente quiero pedir estancias de guardería para mis mascotas durante un periodo de tiempo para que sea atendida.|
|-|
|+ El cliente solicita un periodo de tiempo futuro y disponible y se registra la petición de guardería.|
|- El cliente solicita un periodo de tiempo futuro, pero no disponible, y el sistema rechaza la petición de guardería.|
|- El cliente solicita una estancia en la que se ha alcanzado la capacidad máxima de la guardería y el sistema rechaza la petición.|

**11. Edición de solicitud de estancias de guardería**
|Como cliente quiero poder modificar las estancias de guardería de las mascotas para que pueda darlas por finalizadas antes de lo previsto o ampliarlas.|
|-|
|+ Se edita el periodo de tiempo de la solicitud por un nuevo periodo de tiempo futuro y disponible y el sistema registra los cambios.|
|- Se intenta editar una solicitud ya confirmada por el auxiliar de clínica y el sistema rechaza la edición.|
|- Se edita el periodo de tiempo de la solicitud por un nuevo periodo de tiempo futuro, pero no disponible, y el sistema rechaza los cambios.|
|- Se edita el periodo de tiempo de la solicitud por un nuevo periodo de tiempo pasado y el sistema rechaza los cambios.|

**12. Cancelación de solicitud de estancias de guardería**
|Como cliente quiero poder cancelar las estancias de guardería de mis mascotas para notificar que no se van a realizar las reservas.|
|-|
|+ El cliente cancela una solicitud y el sistema lo permite y elimina la reserva.|
|- Se intenta cancelar una solicitud ya confirmada por el auxiliar de clínica y el sistema rechaza la cancelación.|

**13. Datos estadísticos de estancias**
|Como auxiliar de clínica quiero obtener datos estadísticos de ocupación de la guardería de mascotas por mes para poder gestionar la disponibilidad de plazas de asistencia.|
|-|
|+ El auxiliar de clínica accede a la vista de datos sobre estancia de mascotas y el sistema muestra los datos para el mes actual.|
|+ El auxiliar de clínica accede a la vista de datos sobre estancia de mascotas para un mes anterior y el sistema muestra los datos del mes solicitado.|
|- El auxiliar de clínica accede a la vista de datos sobre estancia de mascotas para un mes futuro y no obtiene dato alguno.|

**14. Confirmar o cancelar una estancia**
|Como auxiliar de clínica quiero poder confirmar o cancelar una solicitud de estancia de mascota realizada por el cliente para mantener un control de las mascotas que permanecen en las instalaciones.|
|-|
|+ El cliente registra una petición de estancia en la clínica para su mascota y el auxiliar confirma la estancia.|
|+ El cliente registra una petición de estancia en la clínica para su mascota y el auxiliar rechaza la estancia.|
|- El auxiliar de clínica no cambia el estado de la estancia por lo que se mantiene pendiente.|

**15. Añadir banners publicitarios**
|Como auxiliar de clínica quiero poder añadir banners publicitarios en la aplicación para obtener mayores beneficios.|
|-|
|+ El auxiliar de clínica intenta añadir un banner publicitario insertando todos los campos necesarios y el banner se añade correctamente.|
|- El auxiliar de clínica intenta añadir un banner publicitario sin especificar la url de la imagen y el sistema no se lo permite.|
|- El auxiliar de clínica intenta añadir un banner publicitario sin especificar la url de la empresa con la que se colabora y el sistema no se lo permite.|

**16. Eliminar banners publicitarios**
|Como auxiliar de clínica quiero poder eliminar banners publicitarios del sistema para finalizar la colaboración con una empresa.|
|-|
|+ El auxiliar de clínica solicita eliminar un banner publicitario y el banner se elimina correctamente.|
|- El auxiliar de clínica trata de eliminar un banner que no ha expirado (la fecha de fin de colaboración es posterior a la actual), por lo que no puede borrarlo.|

**17. Añadir facturas de estancias y visitas**
|Como auxiliar de clínica quiero añadir una factura al registrar una visita o una estancia, en la que el importe dependa de un precio base por tipo de mascota, de las pruebas realizadas (en el caso de las visitas) y del número de días que una mascota permanece en la clínica (para las estancias) para que los clientes puedan conocer dicho precio.|
|-|
|+ El veterinario registra una visita sin pruebas realizadas y el auxiliar crea una factura de la misma con importe igual al precio base por tipo de mascota.|
|+ El veterinario registra una visita con pruebas realizadas y el auxiliar crea una factura de la misma con importe igual al precio base por tipo de mascota más las pruebas realizadas.|
|+ El auxiliar registra una estancia de 5 días y crea una factura de la misma con importe igual al precio base por tipo de mascota más el coste de esos 5 días.|
|- El auxiliar no registra la mascota de la visita o de la estancia por lo que no se genera ninguna factura.|

**18. Editar estado factura**
|Como auxiliar de clínica quiero cambiar el estado de una factura para gestionar la contabilidad de los pagos.|
|-|
|+ El auxiliar de clínica edita el estado de una factura no pagada y el sistema registra el cambio.|
|- El auxiliar de clínica edita el estado de una factura pagada y el sistema rechaza el cambio.|

**19. Historial de facturación de mascotas**
|Como cliente quiero poder ver el historial de facturación de cada una de mis mascotas y tener la opción de filtrarlo por año para poder llevar un control exhaustivo de los pagos realizados.|
|-|
|+ El cliente solicita visualizar el historial de facturación de una de sus mascotas sin filtrado y obtiene todas las facturas asociadas a esa mascota.|
|+ El cliente solicita visualizar el historial de facturación de una de sus mascotas filtrando por un año concreto y obtiene todas las facturas asociadas a esa mascota durante ese año.|
|- El cliente solicita visualizar el historial de facturación de una de sus mascotas filtrando por un año en el que la mascota no estaba registrada y obtiene un historial vacío.|

**20. Historial de facturación de clientes**
|Como auxiliar de clínica quiero poder ver un historial de las facturas de los clientes y tener la opción de filtrarlo por año y/o cliente para conocer los datos económicos de la clínica.|
|-|
|+ El auxiliar de clínica solicita visualizar el historial de facturas de un cliente concreto y obtiene un historial con todas las facturas asociadas a dicho cliente hasta la fecha actual.|
|+ El auxiliar de clínica solicita visualizar el historial de facturas durante un año concreto y obtiene un historial con todas las facturas registradas de todos los clientes durante ese año.|
|+ El auxiliar de clínica solicita visualizar el historial de facturas de un cliente determinado durante un año concreto y obtiene un historial con todas las facturas asociadas a dicho cliente registradas durante ese año.|
|- El auxiliar de clínica solicita visualizar el historial de facturas de un cliente determinado filtrando por un año en el que el cliente no estaba registrado y obtiene un historial vacío.|

**21. Añadir nuevo veterinario**
|Como auxiliar de clínica quiero poder añadir un nuevo veterinario en el sistema para poder ampliar la plantilla de trabajadores en caso de que fuese necesario.|
|-|
|+ El auxiliar de clínica intenta añadir un nuevo veterinario insertando todos los campos necesarios y el veterinario se añade correctamente.|
|- El auxiliar de clínica intenta añadir un nuevo veterinario dejando algún campo vacío sin contar la especialización y el sistema rechaza la creación.|
|- El auxiliar de clínica intenta añadir un nuevo veterinario con un número de teléfono no válido, un nombre de usuario duplicado o una contraseña no válida y el sistema rechaza la creación.|

**22. Editar veterinario**
|Como auxiliar de clínica quiero poder editar un veterinario en el sistema para poder cambiar su especialización en caso de que fuese necesario.|
|-|
|+ El auxiliar de clínica intenta editar un veterinario insertando todos los campos necesarios y el veterinario se actualiza correctamente.|
|- El auxiliar de clínica intenta editar un veterinario dejando algún campo vacío sin contar la especialización y el sistema rechaza la edición.|
|- El auxiliar de clínica intenta editar un nuevo veterinario con un número de teléfono no válido, un nombre de usuario duplicado o una contraseña no válida y el sistema rechaza la edición.|


