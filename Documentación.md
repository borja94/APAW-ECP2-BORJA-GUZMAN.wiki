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


## Leer alumno GET /students/{id}
Ejemplo: Get /students/1

|Parámetros|Respuesta|Respuesta si: <br> id no existe <br> id no entero  |
|--:|---|---|
| -- | OK(200) <br> {{"id":1,"course":2,"title":"matematicas"},[{"id":1,"name":"student1","dni":"00000000x"},{"id":2,"name":"student2","dni":"00000001x"}]}| BAD_REQUEST(400) <br> {"error":"SubjectIdNotFoundException"} <br> {"error":"RequestInvalidException"}   |


