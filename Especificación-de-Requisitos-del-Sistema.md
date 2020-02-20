# 1. Introducción
## 1.1. Alcance del proyecto
## 1.2. Participantes en el proyecto
### 1.2.1. Organizaciones participantes
### 1.2.2. Personas participantes
## 1.3. Objetivos del proyecto
# 2. Información sobre el dominio del problema
## 2.1. Introducción al dominio del problema
## 2.2. Glosario de términos del dominio del problema
# 3. Descripción de la situación actual
## 3.1. Pros y contras de la situación actual
### 3.1.1. Fortalezas de la situación actual
### 3.1.2. Debilidades de la situación actual
## 3.2. Modelos de procesos de negocio actuales
### 3.2.1. Descripción de actores de negocio actuales
### 3.2.2. Descripción de procesos de negocio actuales
## 3.3. Entorno tecnológico actual
### 3.3.1. Descripción del entorno de hardware actual
### 3.3.2. Descripción del entorno de software actual
# 4. Necesidades de negocio
## 4.1. Objetivos de negocio
- **HU-001 - Publicar permutas:** Como ofertante quiero poder añadir una oferta de permuta para poder encontrar un cambio de grupo.
- **HU-002 - Notificaciones de estado:** Como ofertante quiero recibir una notificación para estar enterado de las novedades de mis ofertas.
- **HU-003 - Notificaciones optimizadas:** Como ofertante quiero recibir una notificación de mis posibles ofertas óptimas para estar al tanto de las ofertas que me interesan.
- **HU-004 - Contacto con solicitantes:** Como ofertante quiero una forma de contacto con la persona solicitante para poder concretar los detalles del cambio.
- **HU-005 - Limitaciones de solicitud:** Como ofertante quiero que cada solicitante solo realizar una solicitud para facilitar la búsqueda.
- **HU-006 - Ver propias ofertas:** Como ofertante quiero poder listar mis ofertas para poder organizarlas fácilmente.
- **HU-007 - Solicitar permutas:** Como solicitante quiero poder añadir una solicitud a una oferta para poder realizar un cambio de grupo.
- **HU-008 - Notificaciones de solicitudes:** Como solicitante quiero recibir una notificación para estar enterado de las novedades de mis solicitudes.
- **HU-009 - Ver propias solicitudes:** Como solicitante quiero poder listar mis solicitudes para poder organizarlas fácilmente.
- **HU-010 - Gestión de solicitudes:** Como delegación quiero poder borrar solicitudes duplicadas para evitar el spam.
- **HU-011 - Bloqueo de usuarios:** Como delegación quiero poder banear perfiles para evitar spammers.
- **HU-012 - Gestión de ofertas antiguas:** Como delegación quiero poder gestionar las ofertas inactivas para poder filtrarlas mejor.
- **HU-013 - Incidencias:** Como delegación quiero que los usuarios puedan reportarme las incidencias para poder arreglar los fallos.
- **HU-014 - Reporte de usuarios:** Como delegación quiero que los usuarios puedan reportar a otros usuarios para evitar conflictos.
- **HU-015 - Fácil acceso** Como delegación quiero que la aplicación sea de fácil acceso para que todos los usuarios puedan acceder.
- **HU-016 - Manual de usuario** Como delegación quiero que los usuarios posean un manual de uso para que sepan usar la aplicación.
- **HU-017 - Información sobre métodos alternativos:** Como delegación quiero que los usuarios tengan la información sobre los métodos de cambio de grupos para acelerar el proceso y evitar equivocaciones.
- **HU-018 - Autogeneración de documentación relevante** Como delegación quiero que la aplicación genere automáticamente el documento de permutas para agilizar el proceso.
## 4.2. Modelos de proceso de negocio a implantar
### 4.2.1. Descripción de actores de negocio a implantar
- **Ofertante:** Alumno que oferta una solicitud de permuta.
- **Solicitante:** Alumno interesado en aceptar una solicitud de permuta.
- **Delegación:** Conjunto moderador de la aplicación.
### 4.2.2. Descripción de procesos de negocio a implantar
# 5. Descripción de los subsistemas del sistema a desarrollar
# 6. Catálogo de requisitos del sistema a desarrollar
## 6.1. Requisitos generales del sistema
## 6.2. Casos de uso del sistema
### 6.2.1. Diagramas de casos de uso del sistema
### 6.2.2. Especificación de actores del sistema
### 6.2.3. Especificación de casos de uso del sistema
## 6.3. Requisitos funcionales del sistema
### 6.3.1. Requisitos de información del sistema
- **RI-001 - Información sobre los usuarios:** Como delegación quiero disponer de la siguiente información sobre un usuario:
  - Nombre
  - Titulación
  - Correo electrónico

- **RI-002 - Información sobre las asignaturas:** Como delegación quiero disponer de la siguiente información sobre las asignaturas:
  - Nombre
  - Grado
  - Curso

- **RI-003 - Información sobre las ofertas:** Como delegación quiero disponer de la siguiente información sobre las ofertas de permuta:
  - Usuario ofertante
  - Grado perteneciente
  - Curso en el que se ofrece
  - Grupo de origen
  - Grupos deseados
  - Fecha
  - Asignaturas

- **RI-004 - Información sobre las solicitudes:** Como delegación quiero disponer de la siguiente información sobre las solicitudes de permuta:
  - Oferta solicitada
  - Usuario solicitante
  - Curso del solicitante
  - Fecha

- **RI-005 - Información sobre los baneos:** Como delegación quiero disponer de la siguiente información sobre los baneos de usuario:
  - Usuario baneado
  - Fecha de inicio
  - Fecha de finalización
  - Motivo

- **RI-006 - Información sobre los reportes de errores:** Como delegación quiero disponer de la siguiente información sobre los reportes de errores:
  - Usuario que reporta el error
  - Fecha
  - Estado del reporte
  - Lugar donde ha sucedido el error
  - Descripción del error

- **RI-007 - Información sobre los reportes de usuario:** Como delegación quiero disponer de la siguiente información sobre los reportes de usuarios:
  - Usuario que realiza el reporte
  - Usuario reportado
  - Fecha
  - Descripción del reporte

### 6.3.2. Requisitos de reglas de negocio del sistema
- **RN-001 - Restricción de ofertas:** Un mismo usuario no podrá ofertar más de una permuta por curso simultáneamente.
- **RN-002 - Restricción de solicitudes:** Un mismo usuario no podrá realizar más de una solicitud por oferta.
- **RN-003 - Restricción de uso:** Un usuario que esté baneado no podrá hacer uso del sistema.
- **RN-004 - Eliminación de permutas:** Un usuario no puede eliminar ofertas o solicitudes ajenas.
- **RN-005 - Usuario de la escuela:** No puedes ofrecer o solicitar una permuta si no eres alumno de la ETSII.
- **RN-006 - Solicitudes del mismo grado:** Un usuario no puede solicitar una permuta que no sea del grado en el que está matriculado.
- **RN-007 - Autosolicitudes:** Un usuario no puede solicitarse una permuta a sí mismo.
- **RN-008 - Solicitudes dentro de un mismo grupo:** Un usuario no puede solicitar una permuta a su propio grupo.
- **RN-009 - Acceso del alumnado:** Solo los alumnos pueden acceder al sistema.
- **RN-010 - Asignaturas por curso:** En una oferta solo se podrán incluir asignaturas del curso de la oferta.

### 6.3.3. Requisitos de conducta del sistema
## 6.4. Requisitos no funcionales del sistema
### 6.4.1. Requisitos de fiabilidad del sistema
### 6.4.2. Requisitos de usabilidad del sistema
### 6.4.3. Requisitos de mantenibilidad del sistema
### 6.4.4. Requisitos de eficiencia del sistema
### 6.4.5. Requisitos de portabilidad del sistema
### 6.4.6. Requisitos de seguridad del sistema
### 6.4.7. Otros requisitos no funcionales del sistema
## 6.5. Restricciones técnicas del sistema
## 6.6. Requisitos de integración del sistema
## 6.7. Información sobre trazabilidad
