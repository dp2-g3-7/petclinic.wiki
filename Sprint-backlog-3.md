## Hotfixes del sprint 2

_Appointment_ 
- Que solo se muestren citas futuras en la vista ownerDetails.
- 6 citas máximo por veterinario cada día.
- La misma pet no puede tener dos citas un mismo día.

_Treatment_
- Mostrar una lista de tratamientos activos y otra (debajo) con los tratamientos finalizados.

_Stay_
- Validaciones de fechas (eliminar la del medio).
- Máximo 10 estancias en un día.
- Validar solapamiento de fechas.
- Implementar como solicitud-confirmación.
- No se puede cancelar ni editar una estancia si ya está confirmada.

_Banners_
- Cambiar en el controlador el método delete (que retorne “redirect:/banners”).

_Vet_
- Validación duplicidad de username en la edición.

_Owner_
- Validación duplicidad de username en la edición.

## Nuevas historias de usuario a implementar

**_Pareja 1 (Alejandro y Mario)_**

H14. Añadir tratamientos médicos a una mascota.

H23. Actualizar el tratamiento de una mascota.

H24. Eliminar registros del historial de tratamientos de una mascota.

**_Pareja 2 (Fernando y Jorge)_**

H16. Edición de solicitud de estancias de guardería.

H17. Confirmar o cancelar una estancia.

H18. Actualizar los datos de un medicamento.

H27. Buscar mascotas para adoptar

**_Pareja 3 (Elena y Juan Carlos)_**

H15. Añadir pruebas médicas al sistema.

H20. Actualizar las pruebas médicas.

H21. Aceptar o rechazar un registro de mascota

H25. Solicitar el registro de una nueva mascota.

## Pruebas de interfaz de usuario
- Completas: H01, H02, H04, H05, H13, H15, H17, H29, H07, H23, H21, H14.

***
NOTA 1: Para el 14 de abril deben estar resueltas las correcciones del sprint 2.

NOTA 2: Para el 21 de abril se deben completar, al menos, 3 HU (una por cada pareja). Deben de estar implementadas las funcionalidades y los tests que las prueban.