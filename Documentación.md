![](file:///C:/Users/borja/Downloads/ECP-student-subject.png)
# Introducción
> Gestor de alumnos de asignaturas realizadas.
>
> Esta aplicación permitirá crear asignaturas posibles a realizar y gestionar los alumnos que realizan una determinada asignatura.

## Entities

A continuación presentamos el diagrama de clases del paquete de entidades dado en la primera práctica.

![](https://github.com/borja94/APAW-ECP2-BORJA-GUZMAN/blob/master/docs/ECP-student-subject.png)

#API Rest

## Crear una nueva asignatura POST /subjects

>Solo admite la misma asignatura para un mismo curso, y tampoco no admite llamadas sin información sobre la asignatura a crear

Ejemplo: POST /subjects{Matemáticas:1}

|Entrada|Respuesta|Respuesta sin algún campo o asignatura repetida en un mismo curso|
|--:|---|---|
| subject: <br> String <br> Nombre de la asignatura  <br> curse: <br>int <br> Número del curso | CREATED (201)   | BAD_REQUEST(400) <br> {"error":"FliedsEmptyException"} <br> {"error":"SubjectExistException"}   |


## Leer una asignatura GET /subject/{id}

Ejemplo: Get /subjects/1

|Parámetros|Respuesta|Respuesta si: <br> id no existe <br> id no entero  |
|--:|---|---|
| -- | OK(200) <br> {"id":1,"course":2,"title":"matemáticas"}| BAD_REQUEST(400) <br> {"error":"SubjectIdNotFoundException"} <br> {"error":"RequestInvalidException"}   |


## Listado de los alumnos de una asignatura Get /subjects/{id}/students

Ejemplo: Get /subjects/1/students

|Parámetros|Respuesta|Respuesta si: <br> id no existe <br> id no entero  |
|--:|---|---|
| -- | OK(200) <br> {{"id":1,"course":2,"title":"matematicas"},[{"id":1,"name":"student1","dni":"00000000x"},{"id":2,"name":"student2","dni":"00000001x"}]}| BAD_REQUEST(400) <br> {"error":"SubjectIdNotFoundException"} <br> {"error":"RequestInvalidException"}   |


## Crear un nuevo estudiante POST /students

> No admite llamadas sin algún campo relleno y la fecha debe ir en el formato "dd/MM/yyyy"

Ejemplo: POST /student{"student1":"00000000x":"01/01/1994":1}

|Entrada|Respuesta|Respuesta sin algún campo o asignatura repetida en un mismo curso|
|--:|---|---|
| name: <br> String <br> Nombre del estudiante <br> dni: <br> String <br> Dni del estudiante <br> birthdate: <br> String <br> Fecha de nacimiento del estudiante <br> subjectId: <br>int <br> Id de la asignatura a cursar | CREATED (201)   | BAD_REQUEST(400) <br> {"error":"FliedsEmptyException"} <br> {"error":"SubjectExistException"}   |


## Leer alumno GET /students/{id}
Ejemplo: Get /students/1

|Parámetros|Respuesta|Respuesta si: <br> id no existe <br> id no entero  |
|--:|---|---|
| -- | OK(200) <br> {"id":1,"name":"student1","dni":"00000000x","birthdate":"01/01/1994"}| BAD_REQUEST(400) <br> {"error":"StudentIdNotFoundException"} <br> {"error":"RequestInvalidException"}   |

## Eliminar a un alumno DELETE /student/{id}
Ejemplo: DELETE /student/{1}
> Devuelve en el cuerpo lo borrado

|Parámetros|Respuesta|Respuesta si: <br> id no existe <br> id no entero  |
|--:|---|
| -- | OK(200) <br> {"id":1,"name":"student1","dni":"00000000x","birthdate":"01/01/1994"}|
