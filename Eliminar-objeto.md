### 1. Establecer en una vista el botón/enlace que permite eliminar el objeto.

**Ejemplo de botón para el caso de eliminar Appointment**

*ownerDetails.jsp*

```
<td>
    <spring:url value="/owners/{ownerId}/pets/{petId}/appointments/{appointmentId}/delete" var="deleteAppointmentUrl">
        <spring:param name="ownerId" value="${owner.id}"/>
        <spring:param name="petId" value="${pet.id}"></spring:param>
        <spring:param name="appointmentId" value="${appointment.id}"></spring:param>
    	</spring:url>
    <a href="${fn:escapeXml(deleteAppointmentUrl)}">Delete</a>
</td>
```

### 2. utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá el método que eliminará el objeto. Antes de permitir que se lleve a cabo la acción deben comprobarse varias cosas:

1. El usuario tiene permitido el acceso. 

2. Los atributos/datos pasan la validación. Al igual que en cualquier otro método CRUD, las validaciones a nivel de entidad(atributos) se realizan en el controlador, y las validaciones a nivel de datos (llamada al servicio) se realizan en el servicio.

Tras lo anterior, si se cumplen correctamente las validaciones, desde el servicio se llamaría al repositorio el cual realizaría la acción de borrado. [Creación de repositorio](https://github.com/jorandmol/petclinic/wiki/Creaci%C3%B3n-de-repositorios)

**Ejemplo de método eliminar cita para el caso de eliminar Appointment**

En el método se puede observar una validación a nivel de entidad, no se puede eliminar una cita con 2 dias o menos de antelación.

*AppointmentController.java*

```
@GetMapping(value = "/owners/{ownerId}/pets/{petId}/appointments/{appointmentId}/delete")
public String deleteAppointment(@PathVariable("ownerId") final int ownerId,
		@PathVariable("appointmentId") final int appointmentId, @PathVariable("petId") final int petId,
		final ModelMap model) {

	Appointment appointment = this.appointmentService.getAppointmentById(appointmentId);
	Boolean isYourAppointment = appointment.getOwner().getId().equals(ownerId);

	if (this.securityAccessRequestAppointment(ownerId, petId) && isYourAppointment) {

		Pet pet = this.petService.findPetById(petId);
		Owner owner = this.ownerService.findOwnerById(ownerId);
			
		if (!appointment.getAppointmentDate().minusDays(2).isAfter(LocalDate.now())) {
			model.addAttribute("errors", "No se puede cancelar una cita con 2 dias o menos de antelación");
			model.addAttribute("owner", owner);
			return "owners/ownerDetails";
		} else {
			pet.deleteAppointment(appointment);
			this.appointmentService.deleteAppointment(appointment);
			return "redirect:/owners/{ownerId}";
		}	
	} else {
		return "redirect:/oups";
	}
}
```
