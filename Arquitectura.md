# Arquitectura

## Caso de Prueba de ejemplo: Solicitar un cupo en un curso

![Caso de uso](https://i.imgur.com/vfWe3dL.jpg)

### Curso
Este es el componente donde se ven los detalles del curso, los cupos disponibles actualmente, y el boton de reservar un cupo. Cuando un usuario presiona este boton, se ejecuta handleSolicitarReserva, el cual a su vez le pide al componente Api que se encargue de pedirle al back que realize la reserva.

### Api
Un componente que funciona como 'puente' entre los componentes que renderizan la interfaz gráfica con el backend. Al llegarle el mensaje solicitarCupo, consume el endpoint correspondiente del backend para solicitar la reserva de un cupo como el usuario actual

### CursoWebService
Aquí están definidos todos los endpoints de la api. Las request del front llegan aquí, y se las pasa al service.

### CursoService
Es el puente entre el controller, conteniendo los endpoints a los que llegan las requests, y la clase de persistencia, donde esta la logica de los métodos que interactuan directamente con la base de datos. En esta clase se maneja la interacción con el modelo, y se realizan los pasos para validad JWTs.

### CursoPersistence
Aquí se encuentran métodos para realizar querys sobre la base de datos.



