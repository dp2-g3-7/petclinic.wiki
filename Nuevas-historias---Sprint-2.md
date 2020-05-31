**1. Actualizar los datos de un medicamento**
|Como auxiliar de clínica quiero poder editar los datos de un medicamento para solucionar posibles errores o actualizar dicho objeto.|
|-|
|+ El auxiliar de clínica indica una nueva fecha de vencimiento posterior a la actual y la actualización se completa.|
|- El auxiliar de clínica indica una nueva fecha de vencimiento anterior a la actual y la actualización no se completa.|

**2. Actualizar los tipos de mascota**
|Como auxiliar de clínica quiero poder editar los datos de un tipo de mascota para solucionar posibles errores o actualizar dicho objeto.|
|-|
|+ El auxiliar de clínica indica una nueva tasa, con un número positivo, y la actualización se completa.|
|- El auxiliar de clínica indica un nombre que ya existe en el sistema por lo que la actualización no se completa.|

**3. Actualizar las pruebas médicas**
|Como auxiliar de clínica quiero poder editar los datos de una prueba médica para solucionar posibles errores o actualizar dicho objeto.|
|-|
|+ El auxiliar de clínica indica una nueva descripción para la prueba y la actualización se completa.|
|- El auxiliar de clínica indica un nombre que ya existe en el sistema por lo que la actualización no se completa.|

**4. Aceptar o rechazar un registro de mascota**
|Como auxiliar de clínica quiero poder aceptar o rechazar una solicitud de registro de mascota que ha realizado un cliente para poder controlar el número de mascotas con acceso a la clínica.|
|-|
|+ El auxiliar de clínica acepta la solicitud del registro de mascota y se ingresa como válida en el sistema.|
|- El auxiliar de clínica acepta una solicitud del registro de una mascota que ya ha ingresado anteriormente, produciendo un error.|

**5. Actualizar los datos de una visita**
|Como veterinario quiero poder editar los datos de una visita para solucionar posibles errores o actualizarla.|
|-|
|+ El veterinario indica una nueva descripción de la visita y la actualización se completa.|
|- El veterinario introduce una prueba realizada que ya había sido indicada por lo que la actualización no se completa.|

**6. Actualizar el tratamiento de una mascota**
|Como veterinario quiero poder editar los datos de un tratamiento para solucionar posibles errores o actualizarlo.|
|-|
|+ El veterinario añade un nuevo medicamento y la actualización se completa.|
|- El veterinario añade un medicamento que ya había sido introducido por lo que la actualización no se completa.|

**7. Eliminar registros del historial de tratamientos de una mascota**
|Como veterinario quiero poder eliminar los tratamientos de una mascota para que no se siga tratando.|
|-|
|+|
|-|

**8. Actualizar los datos de perfil de usuario**
|Como cliente quiero poder editar los datos de mi perfil de usuario para solucionar posibles errores o actualizarlo.|
|-|
|+ El cliente introduce una nueva dirección y la actualización se completa.|
|- El cliente introduce un nombre de usuario inválido por lo que la actualización no se completa.|

**9. Solicitar el registro de una nueva mascota**
|Como cliente quiero poder realizar una solicitud de registro de mascota para que pueda gozar de los servicios de la clínica.|
|-|
|+ El cliente introduce los datos correctos de una mascota que no existe en el sistema y se registra la solicitud.|
|- El cliente introduce una fecha de nacimiento futura por lo que no se registra la solicitud.|