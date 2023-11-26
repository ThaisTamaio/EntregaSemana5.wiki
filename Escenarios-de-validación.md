# Escenarios de Prueba E2E para Ghost

## Escenarios en línea (faker) con Cypress

### Escenario 1: Creación y Publicación de un Post
- **Descripción**: Crear un post, agregar título, texto, imágenes y publicarlo.
- **Funcionalidades involucradas**: Crear un post, Agregar multimedia.

### Escenario 2: Modificar un Post Existente
- **Descripción**: Elegir un post publicado, editar su contenido, título e imágenes, y actualizarlo.
- **Funcionalidades involucradas**: Modificar post, Agregar/editar multimedia.

### Escenario 3: Crear un Post y Asignar Tags
- **Descripción**: Crear un nuevo post y asignarle varios tags relevantes.
- **Funcionalidades involucradas**: Crear un post, Crear un tag.

### Escenario 4: Editar un Post y Cambiar sus Tags
- **Descripción**: Seleccionar un post existente, editar su contenido y cambiar o actualizar sus tags.
- **Funcionalidades involucradas**: Modificar post, Editar tags.

### Escenario 5: Eliminar un Tag y Verificar en Post
- **Descripción**: Eliminar un tag de un post existente y verificar que el cambio se refleje correctamente en el post.
- **Funcionalidades involucradas**: Eliminar tag, Verificar en post.

### Escenario 6: Crear un Post, Publicarlo y Luego Editarlo Múltiples Veces
- **Descripción**: Crear y publicar un post, y luego volver a él para hacer múltiples rondas de ediciones.
- **Funcionalidades involucradas**: Crear un post, Modificar post.

### Escenario 7: Crear un Post y luego Agregarle Elementos Multimedia
- **Descripción**: Publicar un post y luego editar para agregar imágenes, videos u otros elementos multimedia.
- **Funcionalidades involucradas**: Crear un post, Agregar/editar multimedia.

### Escenario 8: Crear una Serie de Posts Relacionados con Tags Comunes
- **Descripción**: Publicar una serie de posts que estén interconectados a través de tags comunes.
- **Funcionalidades involucradas**: Crear un post, Asignar tags.

### Escenario 9: Modificar un Post para Cambiar su Enfoque y Actualizar Tags y Multimedia
- **Descripción**: Editar un post para cambiar su enfoque, actualizar sus tags y modificar o añadir elementos multimedia.
- **Funcionalidades involucradas**: Modificar post, Editar tags, Agregar/editar multimedia.

### Escenario 10: Crear un Post y Utilizar la Función de Vista Previa antes de Publicarlo
- **Descripción**: Crear un post y usar la función de vista previa para revisarlo antes de publicarlo.
- **Funcionalidades involucradas**: Crear un post, Vista previa de post.

### Escenario 11: Crear un Post y Programar su Publicación para una Fecha y Hora Futura
- **Descripción**: Crear un post y utilizar la función de programación para que se publique automáticamente en una fecha y hora específicas.
- **Funcionalidades involucradas**: Crear un post, Programar publicación.

### Escenario 12: Crear una Página Estática
- **Descripción**: Crear una página estática, como "Contacto", añadir contenido relevante y publicarla.
- **Funcionalidades involucradas**: Crear una página.

### Escenario 13: Crear una Página y Asignar Tags
- **Descripción**: Crear una nueva página y asignarle varios tags relevantes.
- **Funcionalidades involucradas**: Crear una página, Crear un tag.

### Escenario 14: Editar una Página y Cambiar sus Tags
- **Descripción**: Seleccionar una página existente, editar su contenido y cambiar o actualizar sus tags.
- **Funcionalidades involucradas**: Modificar página, Editar tags.

### Escenario 15: Crear Varias Páginas Estáticas
- **Descripción**: Crear múltiples páginas estáticas, como "Acerca de Nosotros", "Servicios" y "Política de Privacidad".
- **Funcionalidades involucradas**: Crear múltiples páginas.

### Escenario 16: Modificar una Página Estática
- **Descripción**: Seleccionar una página estática existente, editar su contenido y actualizarla.
- **Funcionalidades involucradas**: Modificar página.

### Escenario 17: Eliminar Tag y Verificar en Página
- **Descripción**: Eliminar un tag de una página y verificar que el cambio se refleje correctamente en la página.
- **Funcionalidades involucradas**: Eliminar tag, Verificar en página.

### Escenario 18: Agregar un Miembro y Revisar su Información de Participación
- **Descripción**: Agregar un nuevo miembro y luego verificar que la información de participación se actualice correctamente tras su interacción con las newsletters.
- **Funcionalidades involucradas**: Agregar miembro, Verificar engagement

### Escenario 19: Editar la Información de un Miembro y Cambiar el Estado de la Suscripción a la Newsletter
- **Descripción**: Seleccionar un miembro existente, actualizar su información como nombre o correo electrónico, y cambiar su preferencia de suscripción a la newsletter.
- **Funcionalidades involucradas**: Editar miembro, Gestionar suscripción a newsletters.

### Escenario 20: Agregar Varios Miembros y Exportar su Lista
- **Descripción**: Agregar varios miembros de prueba y utilizar la función de exportar para descargar un archivo con la lista de miembros, asegurándose de que todos los datos se exporten correctamente.
- **Funcionalidades involucradas**: Agregar miembros, Exportar lista de miembros.

## Escenarios A-priori (API) con Kranken

### Escenario 61: Creación y Publicación de un Post
- **Descripción**: Crear un post, agregar título, texto, imágenes y publicarlo.
- **Funcionalidades involucradas**: Crear un post, Agregar multimedia.

### Escenario 62: Modificar un Post Existente
- **Descripción**: Elegir un post publicado, editar su contenido, título e imágenes, y actualizarlo.
- **Funcionalidades involucradas**: Modificar post, Agregar/editar multimedia.

### Escenario 63: Crear un Post y Asignar Tags
- **Descripción**: Crear un nuevo post y asignarle varios tags relevantes.
- **Funcionalidades involucradas**: Crear un post, Crear un tag.

### Escenario 64: Editar un Post y Cambiar sus Tags
- **Descripción**: Seleccionar un post existente, editar su contenido y cambiar o actualizar sus tags.
- **Funcionalidades involucradas**: Modificar post, Editar tags.

### Escenario 65: Eliminar un Tag y Verificar en Post
- **Descripción**: Eliminar un tag de un post existente y verificar que el cambio se refleje correctamente en el post.
- **Funcionalidades involucradas**: Eliminar tag, Verificar en post.

### Escenario 66: Crear un Post, Publicarlo y Luego Editarlo Múltiples Veces
- **Descripción**: Crear y publicar un post, y luego volver a él para hacer múltiples rondas de ediciones.
- **Funcionalidades involucradas**: Crear un post, Modificar post.

### Escenario 67: Crear un Post y luego Agregarle Elementos Multimedia
- **Descripción**: Publicar un post y luego editar para agregar imágenes, videos u otros elementos multimedia.
- **Funcionalidades involucradas**: Crear un post, Agregar/editar multimedia.

### Escenario 68: Crear una Serie de Posts Relacionados con Tags Comunes
- **Descripción**: Publicar una serie de posts que estén interconectados a través de tags comunes.
- **Funcionalidades involucradas**: Crear un post, Asignar tags.

### Escenario 69: Modificar un Post para Cambiar su Enfoque y Actualizar Tags y Multimedia
- **Descripción**: Editar un post para cambiar su enfoque, actualizar sus tags y modificar o añadir elementos multimedia.
- **Funcionalidades involucradas**: Modificar post, Editar tags, Agregar/editar multimedia.

### Escenario 70: Crear un Post y Utilizar la Función de Vista Previa antes de Publicarlo
- **Descripción**: Crear un post y usar la función de vista previa para revisarlo antes de publicarlo.
- **Funcionalidades involucradas**: Crear un post, Vista previa de post.

### Escenario 71: Crear un Post y Programar su Publicación para una Fecha y Hora Futura
- **Descripción**: Crear un post y utilizar la función de programación para que se publique automáticamente en una fecha y hora específicas.
- **Funcionalidades involucradas**: Crear un post, Programar publicación.

### Escenario 72: Crear una Página Estática
- **Descripción**: Crear una página estática, como "Contacto", añadir contenido relevante y publicarla.
- **Funcionalidades involucradas**: Crear una página.

### Escenario 73: Crear una Página y Asignar Tags
- **Descripción**: Crear una nueva página y asignarle varios tags relevantes.
- **Funcionalidades involucradas**: Crear una página, Crear un tag.

### Escenario 74: Editar una Página y Cambiar sus Tags
- **Descripción**: Seleccionar una página existente, editar su contenido y cambiar o actualizar sus tags.
- **Funcionalidades involucradas**: Modificar página, Editar tags.

### Escenario 75: Crear Varias Páginas Estáticas
- **Descripción**: Crear múltiples páginas estáticas, como "Acerca de Nosotros", "Servicios" y "Política de Privacidad".
- **Funcionalidades involucradas**: Crear múltiples páginas.

### Escenario 76: Modificar una Página Estática
- **Descripción**: Seleccionar una página estática existente, editar su contenido y actualizarla.
- **Funcionalidades involucradas**: Modificar página.

### Escenario 77: Eliminar Tag y Verificar en Página
- **Descripción**: Eliminar un tag de una página y verificar que el cambio se refleje correctamente en la página.
- **Funcionalidades involucradas**: Eliminar tag, Verificar en página.

### Escenario 78: Agregar un Miembro y Revisar su Información de Participación
- **Descripción**: Agregar un nuevo miembro y luego verificar que la información de participación se actualice correctamente tras su interacción con las newsletters.
- **Funcionalidades involucradas**: Agregar miembro, Verificar engagement

### Escenario 79: Editar la Información de un Miembro y Cambiar el Estado de la Suscripción a la Newsletter
- **Descripción**: Seleccionar un miembro existente, actualizar su información como nombre o correo electrónico, y cambiar su preferencia de suscripción a la newsletter.
- **Funcionalidades involucradas**: Editar miembro, Gestionar suscripción a newsletters.

### Escenario 80: Agregar Varios Miembros y Exportar su Lista
- **Descripción**: Agregar varios miembros de prueba y utilizar la función de exportar para descargar un archivo con la lista de miembros, asegurándose de que todos los datos se exporten correctamente.
- **Funcionalidades involucradas**: Agregar miembros, Exportar lista de miembros.