La creación de repositorios de cualquier entidad para realizar consultas a la base de datos se realizará de la siguiente manera.

1. Creación de la interfaz NombreEntidadRepository.java

Esta interfaz recogerá la declaración de cabecera de los métodos.

2. Creación de la interfaz SpringDataNombreEntidadRepository.java

Esta interfaz extenderá de la interfaz creada en el punto 1 y de Repository<NombreEntidad, TipoId> proporcionada por Spring Framework.

**Ejemplo para el caso de la entidad Appointment**

*AppointmentRepository.java*
```
@Repository
public interface AppointmentRepository {
    int countAppointmentsByVetAndDay(@Param("vetId") int vetId, @Param("date")LocalDate date);
    
    void delete(Appointment appointment);
    
    void save(Appointment appointment);
    
    Collection<Appointment> findAll();
    
    Appointment findById(Integer id);
}
```
Estas interfaces deben anotarse con la anotación Java @Repository que proporciona el framework.

*SpringDataAppointmentRepository.java*
```
public interface SpringDataAppointmentRepository extends AppointmentRepository, Repository<Appointment, Integer> {
	
    @Query("SELECT COUNT(a) FROM Appointment a WHERE a.vet.id=:vetId AND a.appointmentDate=:date")
    int countAppointmentsByVetAndDay(@Param("vetId") int vetId, @Param("date")LocalDate date);
	
}
```
Las custom queries se especificarán en los SpringDataRepository, tal como se observa en el ejemplo anterior.

