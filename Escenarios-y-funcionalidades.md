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

# Funcionalidades de Ghost para Testing E2E

Este documento describe las funcionalidades clave de la plataforma Ghost que son esenciales para la creación de contenido y la gestión de la comunidad. Se proporciona una descripción detallada de cada funcionalidad para facilitar la comprensión de los flujos de trabajo y la creación de escenarios de prueba E2E.

## Funcionalidades

### 1. Crear un Post
La plataforma Ghost permite a los usuarios expresar sus ideas mediante la creación de posts. Esta funcionalidad es el núcleo de la creación de contenido, donde los usuarios pueden:

- **Agregar Títulos y Texto**: Introducir un título atractivo y contenido textual enriquecido.
- **Incluir Elementos Multimedia**: Añadir imágenes, videos y otros elementos multimedia para complementar el texto y mejorar la experiencia visual del lector.
- **Publicar Contenido**: Hacer que el contenido sea accesible a la audiencia con la opción de publicar inmediatamente o programar para una fecha futura.

### 2. Modificar Post
Mantener el contenido fresco y relevante es crucial. La funcionalidad de modificar posts permite a los usuarios:

- **Editar Contenido Existente**: Actualizar o mejorar el texto y los elementos multimedia para reflejar información actualizada o nuevos insights.
- **Cambiar Configuraciones del Post**: Ajustar la visibilidad, las etiquetas y otras configuraciones para alinear el post con las estrategias de contenido y SEO.

### 3. Crear una Página
Las páginas proporcionan información esencial y permanente en el sitio web. A través de esta funcionalidad, los usuarios pueden:

- **Configurar Páginas Estáticas**: Crear páginas que sirven como pilares del sitio, como "Acerca de", "Contacto" y "Política de Privacidad".
- **Personalizar Contenido**: Diseñar el contenido de estas páginas para reflejar la identidad de la marca o la misión de la entidad.

### 4. Crear un Tag
La organización del contenido facilita a los usuarios la búsqueda y exploración de temas de interés. Los tags permiten:

- **Categorizar Posts**: Agrupar publicaciones bajo temas comunes para una navegación intuitiva.
- **Mejorar la Búsqueda**: Ayudar a los motores de búsqueda y a los usuarios a encontrar contenido relevante a través de etiquetas específicas.

### 5. Agregar Miembro
Una gestión eficaz del equipo es fundamental para el éxito de cualquier plataforma de contenido. Agregar miembros permite:

- **Expandir el Equipo**: Incorporar nuevos colaboradores con facilidades para asignarles roles y niveles de acceso diferenciados.
- **Gestionar Permisos**: Establecer quién puede publicar, editar o administrar distintas secciones del sitio web.

Cada una de estas funcionalidades es crucial para el funcionamiento integral de Ghost y debe ser probada exhaustivamente para garantizar una experiencia de usuario óptima.

