# Casos de uso

<img width="971" height="692" alt="entrega_4" src="https://github.com/user-attachments/assets/6e10cc92-dfe8-4df3-94df-9e9ea8878d3e" />

## Nuevos
Esta entrega incorpora dos nuevas funcionalidades centrales en la experiencia del usuario: el Sistema de Rachas y las Misiones Diarias.

### Sistema de Rachas
El sistema de rachas permite incentivar la constancia del usuario mostrando cuántos días consecutivos se mantiene activo. La racha aumenta diariamente mientras el usuario realiza al menos una lección y se reinicia si pasan uno o más días sin actividad.

Flujo principal
- El usuario inicia sesión o completa una acción que cuenta para la racha.
- El sistema registra la fecha de la última actividad.
- Si la actividad ocurre el día inmediato siguiente, la racha se incrementa.
- Si se detecta un salto de uno o más días, la racha se reinicia a 0.
- El sistema actualiza y persiste la nueva racha.

Flujos alternativos
- Si el usuario realiza múltiples actividades en el mismo día, la racha no aumenta más de una vez.
- Si el usuario no inicia sesión ni completa actividades que aporten a la racha, esta se pierde automáticamente al siguiente login o consulta.

### Misiones diarias
El sistema de misiones diarias asigna objetivos concretos que el usuario puede completar dentro del día. Las misiones se regeneran automáticamente cada 24 horas y permiten premiar la actividad diaria.

Flujo principal
- El usuario accede a su panel de misiones diarias.
- El sistema genera y muestra un conjunto de misiones del día.
- El usuario realiza acciones que aportan progreso (ej.: completar lecciones, ganar BeePoints).
- El sistema actualiza el progreso de cada misión.
- Cuando se cumple el objetivo, la misión se marca como completada.
- Al finalizar el día, el sistema regenera las misiones para la jornada siguiente.

Tipos de misiones soportadas
- Completar un número determinado de lecciones.
- Obtener una cantidad mínima de BeePoints.
- (Se pueden agregar más tipos en futuras entregas.)

Flujos alternativos
- Si el usuario no completa una misión antes del final del día, la misión expira.
- Si ocurre un error en la lectura del progreso, el sistema recalcula el estado usando los registros de actividad del día.

## Modificaciones
Se introdujeron mejoras en la interfaz.

### LoadingSpinner en “Resolver Ejercicios”
La sección de Resolver Ejercicios ahora utiliza el nuevo componente LoadingSpinner, reemplazando el texto simple “Cargando…”.
Este componente ofrece una experiencia visual más consistente con la estética general de BeeWise y brinda una retroalimentación más clara al usuario mientras se cargan los ejercicios.

### LoadingSpinner en “Desafíos”
De la misma manera, la sección de Desafíos también integra el componente LoadingSpinner.