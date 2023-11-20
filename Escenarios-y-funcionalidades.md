# Escenarios de Prueba E2E para Ghost

## Creación y Gestión de Contenido

### Escenario 1: Creación y Publicación de un Post
- **Descripción**: Crear un post, agregar título, texto, imágenes y publicarlo.
- **Funcionalidades involucradas**: Crear un post, Agregar multimedia.
- **Probado con**: Kranken y BackstopJS

### Escenario 2: Modificar un Post Existente
- **Descripción**: Elegir un post publicado, editar su contenido, título e imágenes, y actualizarlo.
- **Funcionalidades involucradas**: Modificar post, Agregar/editar multimedia.
- **Probado con**: Cypress y ResembleJS

### Escenario 4: Editar un Post y Cambiar sus Tags
- **Descripción**: Seleccionar un post existente, editar su contenido y cambiar o actualizar sus tags.
- **Funcionalidades involucradas**: Modificar post, Editar tags.
- **Probado con**: Kranken y BackstopJS

### Escenario 6: Crear un Post, Publicarlo y Luego Editarlo Múltiples Veces
- **Descripción**: Crear y publicar un post, y luego volver a él para hacer múltiples rondas de ediciones.
- **Funcionalidades involucradas**: Crear un post, Modificar post.
- **Probado con**: Cypress y ResembleJS

### Escenario 8: Crear una Serie de Posts Relacionados con Tags Comunes
- **Descripción**: Publicar una serie de posts que estén interconectados a través de tags comunes.
- **Funcionalidades involucradas**: Crear un post, Asignar tags.
- **Probado con**: Kranken y BackstopJS

### Escenario 11: Crear un Post y Programar su Publicación para una Fecha y Hora Futura
- **Descripción**: Crear un post y utilizar la función de programación para que se publique automáticamente en una fecha y hora específicas.
- **Funcionalidades involucradas**: Crear un post, Programar publicación.
- **Probado con**: Cypress y ResembleJS

### Escenario 12: Crear una Página Estática
- **Descripción**: Crear una página estática, como "Contacto", añadir contenido relevante y publicarla.
- **Funcionalidades involucradas**: Crear una página.
- **Probado con**: Kranken y BackstopJS

### Escenario 15: Crear Varias Páginas Estáticas
- **Descripción**: Crear múltiples páginas estáticas, como "Acerca de Nosotros", "Servicios" y "Política de Privacidad".
- **Funcionalidades involucradas**: Crear múltiples páginas.
- **Probado con**: Cypress y ResembleJS

## Gestión de Miembros

### Escenario 18: Agregar un Miembro y Revisar su Información de Participación
- **Descripción**: Agregar un nuevo miembro y luego verificar que la información de participación se actualice correctamente tras su interacción con las newsletters.
- **Funcionalidades involucradas**: Agregar miembro, Verificar engagement
- **Probado con**: Cypress y ResembleJS

### Escenario 19: Editar la Información de un Miembro y Cambiar el Estado de la Suscripción a la Newsletter
- **Descripción**: Seleccionar un miembro existente, actualizar su información como nombre o correo electrónico, y cambiar su preferencia de suscripción a la newsletter.
- **Funcionalidades involucradas**: Editar miembro, Gestionar suscripción a newsletters.
- **Probado con**: Kranken y BackstopJS

