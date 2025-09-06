# Frontend

## Pages

### Practice.tsx

`PracticePage` es un componente de React que renderiza ejercicios interactivos de una lección obtenida desde la API. Soporta dos tipos de preguntas: verdadero/falso y opción múltiple con arrastrar/soltar o clic. Gestiona el estado de la respuesta del usuario, feedback inmediato (correcto/incorrecto), animaciones de selección, reintentos de ejercicios fallidos y muestra un resumen al finalizar.

### Home.tsx

El componente `Home` es una vista principal de la aplicación que se encarga de mostrar una lista de lecciones disponibles. Al renderizarse, realiza una solicitud HTTP para obtener los datos desde el backend y los muestra utilizando el componente LessonPath, todo dentro de un layout general (MainLayout).


# Backend

## Controller

### ExerciseController
Es el controller que se encarga de alta, baja y modificacion de ejercicios


### LessonController
Es el controller que se encarga de modificar, actualizar, añadir y borrar las lecciones

### TestController

Es un controller que se uso para pruebas de conexion con la base de datos y el CORS

## Service

### ExcersiveService

Es una interfaz que tiene varios metodos de operaciones con los ejercicios.

### LessonService

Es una interfaz que tiene varios metodos de operaciones con las lecciones.

### ExerciseServiceImpl

La clase `ExerciseServiceImpl` es una implementación del servicio ExerciseService que gestiona operaciones CRUD (crear, leer, actualizar, eliminar) sobre ejercicios de tipo abierto y de opción múltiple. Utiliza un repositorio (ExerciseRepository) para interactuar con la base de datos y está anotada con @Service y @Transactional, lo que indica que es un componente de servicio de Spring y que sus métodos se ejecutan dentro de una transacción.

### LessonServiceImpl

La clase `LessonServiceImpl` implementa la interfaz LessonService y se encarga de gestionar las operaciones relacionadas con las lecciones (Lesson) y su asociación con ejercicios (Exercise). Utiliza los repositorios LessonRepository y ExerciseRepository para interactuar con la base de datos. Está anotada con @Service y @Transactional, lo que indica que es un componente de servicio de Spring y que sus métodos se ejecutan dentro de una transacción.

## Config

### Cors Config

La clase `CorsConfig` configura las políticas de CORS (Cross-Origin Resource Sharing) para la aplicación Spring. Permite que el frontend (por ejemplo, una aplicación React corriendo en http://localhost:5173) pueda comunicarse con el backend sin restricciones de origen, lo cual es esencial durante el desarrollo local.

## Model

### Exercise

`Exercise` es una clase abstracta que representa la estructura base de un ejercicio dentro del sistema. Está diseñada para ser extendida por tipos específicos de ejercicios, como los de opción múltiple o abiertos. Utiliza JPA para mapearse como entidad en la base de datos y emplea herencia con estrategia JOINED, lo que permite almacenar subtipos en tablas separadas pero relacionadas.

### Lesson

La clase `Lesson` representa una lección dentro del sistema educativo. Cada lección contiene un título, una descripción opcional y una lista de ejercicios asociados. Está mapeada como una entidad JPA para su persistencia en base de datos y utiliza validaciones para asegurar la integridad de los datos.

### MultipleChoiceExercise

La clase `MultipleChoiceExercise` representa un tipo específico de ejercicio con opciones múltiples. Hereda de la clase abstracta Exercise y agrega una lista de opciones posibles para responder la pregunta. Está mapeada como entidad JPA y utiliza validaciones para asegurar que las opciones no estén vacías.

### OpenExercise

La clase `OpenExercise` representa un tipo de ejercicio de respuesta abierta, donde el usuario debe escribir directamente la respuesta sin seleccionar entre opciones. Hereda de la clase abstracta Exercise y está mapeada como una entidad JPA para su persistencia en la base de datos.

## Exception

### ExerciseNotFoundException 

`ExerciseNotFoundException` es una excepción personalizada que extiende de RuntimeException. Se utiliza para indicar que no se ha encontrado un ejercicio con el ID especificado en las operaciones del servicio.

### GlobalExceptionHandler 

La clase `GlobalExceptionHandler` centraliza el manejo de excepciones en la aplicación Spring. Está anotada con @ControllerAdvice, lo que permite interceptar excepciones lanzadas por cualquier controlador y devolver respuestas HTTP personalizadas. Esto mejora la experiencia del cliente y facilita la depuración.

### InvalidIdException 

Se utiliza para indicar que se ha proporcionado un identificador (ID) inválido en operaciones que requieren un valor positivo y no nulo.

### LessonAlreadyExistsException 

Se utiliza para indicar que una lección ya existe.

### LessonNotFoundException

Se utliza para indicar que una lección no existe.


# PostgreSQL

* Exercise - Contiene a los ejercicios cargados
* Lesson - Contiene a las lecciones
* MultipleChoiceExercise - Es una tabla que tiene ID de ejercicios que son multiple choice
* MultipleChoiceExerciseOptions - Es una tabla que contiene las opciones de los ejercicios que son multiple choice
* OpenExercise - Contiene los ID de los ejercicios que son de tipo OPEN