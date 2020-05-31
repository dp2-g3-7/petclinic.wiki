![insercion](https://user-images.githubusercontent.com/56033673/79226131-28843500-7e5e-11ea-88c2-29c429ef6f80.png)

### 1. Establecer en una vista del formulario el botón que permite la inserción.

**Ejemplo de botón para el caso de añadir Appointment**

*createOrUpdateAppointmentForm.jsp*

```
<div class="form-group">
   <div class="col-sm-offset-2 col-sm-10">
         <button class="btn btn-default" type="submit">
         <c:choose>
         <c:when test="${!edit}">New</c:when>
         <c:otherwise><!--BOTÓN PARA EDITAR--></c:otherwise>
         </c:choose> Appointment</button>
    </div>
</div>
```

### 2. Utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá el método que recogerá la petición. Antes de permitir que se lleve a cabo la acción debe comprobarse que el usuario tiene permitido el acceso. Pasos:

1. Construir el validador de la entidad si fuera necesario. 

En el validador se comprobarán las restricciones que contengan los atributos de la entidad. Por ejemplo que x atributo no sea vacío. 

**Ejemplo de validador para el caso de añadir Appointment**

*AppointmentContoller.java*

```
@InitBinder("appointment")
public void initPetBinder(WebDataBinder dataBinder) {
	dataBinder.setValidator(new AppointmentValidator());
}
```

*AppointmentValidator.java*

```
public class AppointmentValidator implements Validator {

	public void validate(Object obj, Errors errors) {
		Appointment appointment = (Appointment) obj;
		
		if (appointment.getAppointmentDate() == null) {
			errors.rejectValue("appointmentDate", "required", "required");
		}
		
		if(appointment.getAppointmentDate()!= null && appointment.getAppointmentDate().isBefore(LocalDate.now())) {
			errors.rejectValue("appointmentDate", "Register date must be equal of after now", "Register date must be equal of after now");
		}
		
		if (appointment.getDescription().isEmpty() || appointment.getDescription() == null) {
			errors.rejectValue("description", "empty", "cannot be empty");
		}
			
	}

	public boolean supports(Class<?> clazz) {
		return Appointment.class.isAssignableFrom(clazz);
	}
}
```
2. Construir el método de creación de appointment.

En primer lugar, se comprobará que el usuario tiene permisos para solicitar una nueva cita. En el caso en el que el usuario tenga acceso:

 1. Se comprobará si los atributos de la entidad tienen errores (pudiera ser por los '@' o por el 'validator'), y si los tiene, implicaría el retorno a la vista del formulario con los errores.

 2. Se intentará guardar el objeto en la BD. Si hubiera una restricción orientada a datos (cualquiera que implique llamar al servicio) el servicio se encargaría de lanzar la excepción, la cual, se recogería en el controlador e implicaría el retorno a la vista del formulario con los errores.

 3. Una vez que el objeto sin errores llegue al servicio, se llamará al repositorio. [Creación de repositorios](https://github.com/jorandmol/petclinic/wiki/Creaci%C3%B3n-de-repositorios)

**Ejemplo de método que recoge la petición post para el caso de añadir Appointment**

En este método se hace uso de un try/catch, esto es debido a que existe una restricción a nivel de datos (siguiente método).

*AppointmentController.java*

```
@PostMapping(value = "/owners/{ownerId}/pets/{petId}/appointments/new")
public String processNewAppointmentForm(@Valid Appointment appointment, final BindingResult result,
		@PathVariable("ownerId") int ownerId, @PathVariable("petId") int petId,
		@RequestParam("ownerIdOld") Integer ownerIdOld, @RequestParam("petIdOld") Integer petIdOld,
		@ModelAttribute("vet") final Integer vetId, final ModelMap model) {

	if (this.securityAccessRequestAppointment(ownerIdOld, petIdOld) && petIdOld.equals(petId) && ownerIdOld.equals(ownerId)) {
		model.put("appointmentPet", appointment.getPet());
			
		Owner owner = this.ownerService.findOwnerById(ownerIdOld);
		Pet pet = this.petService.findPetById(petIdOld);
		appointment.setPet(pet);
		appointment.setOwner(owner);

                //1-
		if (result.hasErrors()) {
			model.addAttribute("appointment", appointment);
			return AppointmentController.VIEWS_PETS_CREATE_OR_UPDATE_APPOINTMENT_FORM;

		} else {

                        //2-
			try {
				this.appointmentService.saveAppointment(appointment, vetId);
			} catch (VeterinarianNotAvailableException e) {
				model.put("vetError", "Este veterinario ya tiene el máximo de citas para ese día");
				return AppointmentController.VIEWS_PETS_CREATE_OR_UPDATE_APPOINTMENT_FORM;
			}
			return "redirect:/owners/{ownerId}";
		}

	} else {
		return "redirect:/oups";
	}
}
```

**Ejemplo del servicio para el caso de añadir Appointment**

En este método se puede observar una validación a nivel de datos. Restricción: "Un veterinario no puede tener más de 4 citas asignadas en un día". Como podemos visualizar, es necesario una consulta a la BD (llamada al servicio).

*AppointmentService.java*

```
@Transactional
public void saveAppointment(final Appointment appointment, Integer vetId) throws VeterinarianNotAvailableException {
	if (countAppointmentsByVetAndDay(vetId, appointment.getAppointmentDate()) > 3) {
	    throw new VeterinarianNotAvailableException();
        } else {
            Vet vet = this.vetRepository.findById(vetId).get();
            LocalDate requestDate = LocalDate.now();
            appointment.setVet(vet);
            appointment.setAppointmentRequestDate(requestDate);
            this.appointmentRepository.save(appointment);
        }
}
```

*AppointmentService.java*

```
@Transactional
public int countAppointmentsByVetAndDay(int vetId, LocalDate date) {
    return this.appointmentRepository.countAppointmentsByVetAndDay(vetId, date);
}
```