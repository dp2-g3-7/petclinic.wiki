![obtencionForm](https://user-images.githubusercontent.com/56033673/79227095-b0b70a00-7e5f-11ea-971b-f3d5cb72586d.png)

### 1. Establecer en una vista/menú el botón/enlace que permite la consulta.

**Ejemplo de botón para el caso de editar Appointment**

*ownerDetails.jsp*

```
<td>
    <spring:url value="/owners/{ownerId}/pets/{petId}/appointments/{appointmentId}/edit" var="editAppointmentUrl">
        <spring:param name="ownerId" value="${owner.id}"/>
        <spring:param name="petId" value="${pet.id}"/>
        <spring:param name="appointmentId" value="${appointment.id}"/>
    </spring:url>
    <a href="${fn:escapeXml(editAppointmentUrl)}">Edit</a>
</td>
```
### 2. Utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá el método que recogerá la petición. Antes de permitir que se lleve a cabo la acción debe comprobarse que el usuario tiene permitido el acceso. Pasos:

1. Validar el usuario. Para ello:

    1. Se hace uso del método externo que evalúa si es un owner, si el owner que edita la cita es el logueado y si el 
       animal para el que se edita la cita es propiedad del owner.

    2. Se comprueba si el appointment que se quiere editar es del owner que intenta editarla. 

2. Se añaden los atributos que queremos que se muestren en la vista y por último se redirige a la vista.

**Ejemplo de método externo para restringir el acceso a usuarios para el caso de añadir Appointment**

Se puede observar que se comprueba que: únicamente puede ser creada por un owner, el owner para el que se está creando la cita es el logueado y el animal que necesita la cita es propiedad del owner que la crea.

*AppointmentController.java*

```
private Boolean securityAccessRequestAppointment(Integer ownerId, Integer petId) {

	Boolean res = false;
	String authority = SecurityContextHolder.getContext().getAuthentication().getAuthorities().stream()
			.collect(Collectors.toList()).get(0).toString();
	String username = SecurityContextHolder.getContext().getAuthentication().getName();

	Owner owner = this.ownerService.findOwnerById(ownerId);
	Pet pet = this.petService.findPetById(petId);
	Boolean isHisPet = owner.getPets().contains(pet);

	if (authority.equals("owner") && username.equals(owner.getUser().getUsername()) && isHisPet) {
		res = true;
	}
	return res;
}
```

**Ejemplo de método que recoge la petición get para el caso de editar Appointment**

*AppointmentController.java*

```
@GetMapping(value = "/owners/{ownerId}/pets/{petId}/appointments/{appointmentId}/edit")
public String initAppointmentEditForm(@PathVariable("appointmentId") final int appointmentId,
	@PathVariable("petId") final int petId, @PathVariable("ownerId") final int ownerId, final ModelMap model) {

	Appointment appointment = this.appointmentService.getAppointmentById(appointmentId);
	Boolean isYourAppointment = appointment.getOwner().getId().equals(ownerId);

	if (this.securityAccessRequestAppointment(ownerId, petId) && isYourAppointment) {
		model.put("appointmentPet", appointment.getPet());
		model.addAttribute("appointment", appointment);
		model.put("edit", true);
		return AppointmentController.VIEWS_PETS_CREATE_OR_UPDATE_APPOINTMENT_FORM;
	} else {
		return "redirect:/oups";
	}
}
```

### 3. Añadir los aspectos necesarios a la vista del formulario.

**Ejemplo de vista para el caso de editar Appointment**

*createOrUpdateAppointmentForm.jsp*

```
<petclinic:layout pageName="owners">
    <jsp:attribute name="customScript">
        <script>
            $(function () {
                $("#appointmentDate").datepicker({dateFormat: 'yy/mm/dd'});
            });
        </script>
    </jsp:attribute>
    <jsp:body>
        <h2><c:if test="${!edit}">New </c:if>Appointment</h2>
                       
		<b>Pet</b>
        <table class="table table-striped">
            <thead>
            <tr>
                <th>Name</th>
                <th>Birth Date</th>
                <th>Type</th>
                <th>Owner</th>
            </tr>
            </thead>
            <tr>
                <td><c:out value="${appointmentPet.name}"/></td>
                <td><petclinic:localDate date="${appointmentPet.birthDate}" pattern="yyyy/MM/dd"/></td>
                <td><c:out value="${appointmentPet.type.name}"/></td>
                <td><c:out value="${appointmentPet.owner.firstName} ${appointmentPet.owner.lastName}"/></td>
            </tr>
        </table>

        <form:form modelAttribute="appointment" class="form-horizontal">
        	<input type="hidden" id="petIdOld" name="petIdOld" value="${appointmentPet.id}">
            <input type="hidden" id="ownerIdOld" name="ownerIdOld" value="${appointmentPet.owner.id}">
            <div class="form-group has-feedback">
                <c:choose>
                    <c:when test="${!edit}">

                         <!--FORMULARIO PARA AÑADIR APPOINTMENT -->

                    </c:when>
                    <c:otherwise>
                        <petclinic:inputField label="Date" name="appointmentDate"/>
                        <div class="form-group">
                            <label class="col-sm-2 control-label">Description</label>
                            <div class="col-sm-10">
                                <p><c:out value="${appointment.description}" /></p>
                                <input type="hidden" name="description" value="${appointment.description}">
                            </div>
                        </div>
                        <div class="form-group">
                            <label class="col-sm-2 control-label">Vet</label>
                            <div class="col-sm-10">
                                <select name="vet" class="form-control" readonly>
                                    <c:forEach items="${vets}" var="vet">
                                        <c:if test="${appointment.vet.id == vet.id}">
                                            <option value="${vet.id}" selected>${vet.firstName}&nbsp;${vet.lastName}</option>
                                        </c:if>
                                    </c:forEach>
                                </select>
                                <c:out value="${vetError}" />
                            </div>
                        </div>
                    </c:otherwise>
                </c:choose>
            </div>

             <!--BOTÓN PARA ACTUALIZAR APPOINTMENT -->

        </form:form>
    </jsp:body>

</petclinic:layout>
```
