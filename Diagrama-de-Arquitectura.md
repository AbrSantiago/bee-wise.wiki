# Arquitectura
## Caso de uso de ejemplo: Resolución de un ejercicio

<img width="900" height="450" alt="image" src="https://github.com/user-attachments/assets/905b6932-ff1d-4f7d-b7ff-e77e5b6a8ab5" />


## Componentes

### Frontend

* PracticePage.tsx

  * Es la pantalla donde se muestran los ejercicios a realizar.

### Backend

* LessonController.java

  * Gestiona las peticiones de frontend, en este caso es el encargado de proveerle las lecciones al frontend.

* LessonService.java

  * Es el encargado de comunicarse con la base de datos (Por medio del ORM) y obtener las lecciones.

* UserController.java

  * Gestiona las peticiones de frontend, en este caso es el encargado de actualizar el avance del usuario.

* UserService.java

  * Es el encargado de comunicarse con la base de datos (Por medio del ORM) y actualizar el avance del usuario.

### Base de datos

* La base de datos esta hecha con PostgreSQL