# Sistema para gestionar las calificaciones de los estudiantes.


## Desarrolladores
     Jose Abad
     Paul Ramon
     Tania Granda

## Objetivos

### General 
       Crear un sistema para apoyar a los docentes en el control y seguimiento de las notas de sus estudiantes.

	
### Específicos
       * Gestionar las notas de los estudiantes.
       * Mostrar estadísticas de las calificaciones de los estudiantes.
       * Generar reportes de las notas por grupos de estudiantes. 

## Requerimientos

       1. RF1: El sistema permitirá registrarse mediante un formulario en donde el docente debe ingresar(nombres, apellidos, celular, correo, contraseña, 
               datos de la institución).
       2. RF2: El sistema permitirá añadir, modificar y eliminar grupos, los cuales estarán compuestos por: Niveles, paralelos, materias y estudiantes.
       3. RF3: El sistema permitirá crear, modificar y eliminar actividades(tareas, evaluaciones, talleres, proyectos, etc).
       4. RF4: El sistema permitirá ingresar,modificar y eliminar notas de las actividades de los estudiantes.
       5. RF5: El sistema mostrará de forma gráfica las notas de los estudiantes.
       6. RF6: El sistema mostrará las estadísticas generales del grupo.
       7. RF7: El sistema permitirá generar un reporte general de las calificaciones del grupo.
       8. RF8: El sistema permitirá generar un reporte estadístico(promedio de los grupos, promedio más alto de los grupos, promedio más bajo, promedio 
               de materias) de los diferentes grupos.

## Arquitectura
### Módulos
      * Módulo de registro
      * Módulo de gestión de grupos
      * Módulo de calificaciones
      * Módulo de estadísticas

### Casos de Uso
* Registro

  [![1.png](https://i.postimg.cc/x8CpkJ0V/1.png)](https://postimg.cc/cgpB2JgF)

* Grupos

  [![2.png](https://i.postimg.cc/1z3v7Vqn/2.png)](https://postimg.cc/NKZ85MbB)

* Calificación

  [![3.png](https://i.postimg.cc/v8V3Kscz/3.png)](https://postimg.cc/t79318dZ)

* Estadisticas

  [![4.png](https://i.postimg.cc/ncKTHGK9/4.png)](https://postimg.cc/7f6S97Wq)

### Diagrama de clases
[![Gesti-n-De-Calificaciones.png](https://i.postimg.cc/BnvfKyxk/Gesti-n-De-Calificaciones.png)](https://postimg.cc/GH6f0Xgx)

### Modelo de datos
![modelo de datos](https://cacoo.com/diagrams/yQhNNIDx20AoxCo8-8D768-w1200-h900.png)