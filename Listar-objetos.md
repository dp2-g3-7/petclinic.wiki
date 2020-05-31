### 1. Establecer en una vista el botón/enlace que permite ir al listado.

**Ejemplo de botón para el caso de listar stays**

*ownerDetails.jsp*

```
<dt>
    <spring:url value="/owners/{ownerId}/pets/{petId}/stays" var="stayUrl">
        <spring:param name="ownerId" value="${owner.id}"/>
        <spring:param name="petId" value="${pet.id}"/>
    </spring:url>
    <a href="${fn:escapeXml(stayUrl)}">Stays</a>
</dt>
```

### 2. Utilizar el controlador adecuado NombreEntidadController.java.

Esta clase contendrá el método que realizará el listado de objetos. 
En este, debemos realizar una consulta a la BD para conseguir los objetos que queremos listar, estos se almacenarán en atributos que permitirán obtener los datos en la vista y, por último, se redirige a la vista del listado.

**Ejemplo del método para el caso de listar stays**

En este método podemos observar que se solicitan dos objetos de la BD, esto es debido a que se realizan "dos" listados. 
En primer lugar, se detallan las propiedades de la mascota. 
En segundo lugar, se enumeran las estancias de dicha mascota ordenadas por fecha de entrada. En este caso, se realiza el comparador en el controlador pues solicitamos pet en el servicio y obtenemos las estancias en el controlador reutilizando un método ya creado.

*StayController.java*

```
@GetMapping(value = "/owners/*/pets/{petId}/stays")
public String initStayList(@PathVariable("petId") int petId, Map<String, Object> model) {
	Pet pet = this.petService.findPetById(petId);
	List<Stay> stays= pet.getStays().stream().sorted((a,b)->
            a.getRegisterDate().compareTo(b.getRegisterDate())).collect(Collectors.toList());
	model.put("stays", stays);
	model.put("pet", pet);
	return "pets/staysList";
}
```

### 3. Utilizar el servicio adecuado NombreEntidadService.java.

Esta clase contendrá el método que obtendrá los objetos para realizar el listado. 
En este, debemos realizar una consulta a la BD para conseguir los objetos que queremos listar, y ordenar o restringir los datos que no queremos que se impriman.

**Ejemplo del método para el caso de listar stays**

En este caso, como se está solicitando una pet por id, se llama al PetService.java.

*PetService.java*

```
@Transactional(readOnly = true)
public Pet findPetById(int id) throws DataAccessException {
	return petRepository.findById(id);
}
```

### 4. Utilizar el repositorio adecuado NombreEntidadRepository.java.

Esta clase contendrá el método que obtendrá los objetos para realizar el listado. Para consultar como crear un repositorio correctamente accede a [creación de repositorio](https://github.com/jorandmol/petclinic/wiki/Creaci%C3%B3n-de-repositorios).

### 5. Crear la vista del listado nombreEntidadPluralList.jsp.

**Ejemplo de vista para el caso de listar stays**

*staysList.jsp*

```
<petclinic:layout pageName="stays">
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
            <td><c:out value="${pet.name}"/></td>
            <td><petclinic:localDate date="${pet.birthDate}" pattern="yyyy/MM/dd"/></td>
            <td><c:out value="${pet.type.name}"/></td>
            <td><c:out value="${pet.owner.firstName} ${pet.owner.lastName}"/></td>
        </tr>
    </table>


    <h2>Stays</h2>
    <table id="medicinesTable" class="table table-striped">
        <thead>
        <tr>
        	<th>Register date</th>
        	<th>Release date</th>
        	<th>Actions</th>
        </tr>
        </thead>
        <tbody>
        <c:forEach items="${stays}" var="stay">
            <tr>
                <td>
                   <c:out value="${stay.registerDate}"/>
                </td>
                <td>
                   <c:out value="${stay.releaseDate}"/>
                </td> 
            </tr>
        </c:forEach>
        </tbody>
    </table>
    <div>
</petclinic:layout>
```
