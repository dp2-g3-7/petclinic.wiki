![obtencionForm](https://user-images.githubusercontent.com/44238816/78765035-b0160380-7987-11ea-93d3-a2dbe198669b.jpeg)

### 1. Establecer en una vista/menú el botón/enlace que permite la consulta.

**Ejemplo de botón para el caso de añadir Appointment**

*ownerDetails.jsp*
```
<tr>
    <td>
        <spring:url value="/owners/{ownerId}/pets/{petId}/appointments/new" var="appointmentUrl">
            <spring:param name="ownerId" value="${owner.id}"/>
            <spring:param name="petId" value="${pet.id}"/>
        </spring:url>
        <a href="${fn:escapeXml(appointmentUrl)}" class="btn btn-default">Add Appointment</a>
    </td>
</tr>
```

### 2. Crear o utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá el método que recogerá la petición. Antes de permitir que se lleve a cabo la acción debe comprobarse que el usuario tiene permitido el acceso. Opciones:

1. Validar el usuario. Tras esto crear el objeto vacío, añadir los atributos que queremos que se muestren en la vista y por último redirigir a la vista.

2. (Menos recomendable) Al realizarse una petición que se ejecute el método de inicialización (loadObject). Tras esto, que el método que recoge la petición valide el usuario y por último redirigir a la vista.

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

**Ejemplo de método que recoge la petición get para el caso de añadir Appointment**

*AppointmentController.java*

```
@GetMapping(value = "/owners/{ownerId}/pets/{petId}/appointments/new")
public String initNewAppointmentForm(@PathVariable("ownerId") final int ownerId,
	@PathVariable("petId") final int petId, ModelMap model) {

	if (this.securityAccessRequestAppointment(ownerId, petId)) {
		Owner owner = this.ownerService.findOwnerById(ownerId);
		Pet pet = this.petService.findPetById(petId);
			
		Appointment appointment = new Appointment();
		appointment.setOwner(owner);
		appointment.setPet(pet);
			
		model.addAttribute("appointment", appointment);
		model.put("appointmentPet", appointment.getPet());
			
		return AppointmentController.VIEWS_PETS_CREATE_OR_UPDATE_APPOINTMENT_FORM;
	} else {
		return "redirect:/oups";
	}
}
```

### 3. Crear la vista del formulario createOrUpdateObjetoForm.jsp.

**Ejemplo de vista para el caso de añadir Appointment**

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
                        <petclinic:inputField label="Date" name="appointmentDate"/>
                        <petclinic:inputField label="Description" name="description"/>
                        <div class="form-group">
                            <label class="col-sm-2 control-label">Vet</label>
                            <div class="col-sm-10">
                                <select name="vet" class="form-control">
                                    <c:forEach items="${vets}" var="vet">
                                        <option value="${vet.id}">${vet.firstName}&nbsp;${vet.lastName}</option>
                                    </c:forEach>
                                </select>
                                <c:out value="${vetError}" />
                            </div>
                        </div>
                    </c:when>
                    <c:otherwise>
                        
                    <!--FORMULARIO EDICIÓN SI EXISTE DICHA FUNCIONALIDAD-->

                    </c:otherwise>
                </c:choose>
            </div>

          <!--BOTÓN PARA AÑADIR APPOINTMENT -->

        </form:form>
    </jsp:body>

</petclinic:layout>

```