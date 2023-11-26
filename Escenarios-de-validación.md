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

### Escenario 21: Publicar un Post con Título Excesivamente Largo
- **Descripción**: Intentar crear un post con un título que exceda el límite máximo de caracteres permitidos.
- **Funcionalidades involucradas**: Creación de post, Validación de longitud de título.

### Escenario 22: Creación de Post con Contenido Vacío
- **Descripción**: Crear un post sin agregar contenido en el cuerpo del texto.
- **Funcionalidades involucradas**: Creación de post, Validación de contenido.

### Escenario 23: Uso de Tags No Permitidos en un Post
- **Descripción**: Agregar tags que contengan caracteres especiales o que excedan la longitud máxima permitida.
- **Funcionalidades involucradas**: Creación de post, Validación de tags.

### Escenario 24: Verificar Agregado de Miembro en Dashboard
- **Descripción**: Agregar un nuevo miembro y verificar que su adición se refleje correctamente en el dashboard de Ghost.
- **Funcionalidades involucradas**: Agregar miembro, Visualización en dashboard.

### Escenario 25: Programar Publicación con Fecha Pasada
- **Descripción**: Programar un post para ser publicado en una fecha y hora que ya han pasado.
- **Funcionalidades involucradas**: Programación de publicación de post, Validación de fecha.

### Escenario 26: Editar Post para Eliminar Todo el Contenido
- **Descripción**: Editar un post existente eliminando todo su contenido y título.
- **Funcionalidades involucradas**: Edición de post, Validación de contenido.

### Escenario 27: Crear Página Estática sin Título
- **Descripción**: Intentar crear una página estática sin asignarle un título.
- **Funcionalidades involucradas**: Creación de página estática, Validación de campos requeridos.

### Escenario 28: Asignar Tags Incorrectos a una Página
- **Descripción**: Agregar tags que no existen o son inválidos a una página.
- **Funcionalidades involucradas**: Creación/edición de página, Validación de tags.

### Escenario 29: Eliminar Contenido de Página y Guardar
- **Descripción**: Editar una página existente y eliminar todo su contenido antes de guardar.
- **Funcionalidades involucradas**: Edición de página, Validación de contenido.

### Escenario 30: Agregar un Miembro con Correo Electrónico Inválido
- **Descripción**: Intentar agregar un nuevo miembro utilizando un formato de correo electrónico no válido.
- **Funcionalidades involucradas**: Agregar miembro, Validación de correo electrónico.

### Escenario 31: Crear un Post con Excerpt Normal
- **Descripción**: Crear un post incluyendo un excerpt (resumen) de longitud normal y verificar su correcta visualización.
- **Funcionalidades involucradas**: Creación de post, Gestión de excerpt.

### Escenario 32: Crear un Post con Excerpt Muy Largo
- **Descripción**: Intentar crear un post con un excerpt que exceda la longitud máxima permitida y verificar cómo lo maneja el sistema.
- **Funcionalidades involucradas**: Creación de post, Validación de longitud de excerpt.

### Escenario 33: Modificar Página Estática con URL Inválida
- **Descripción**: Cambiar la URL de una página a un formato que no sea válido.
- **Funcionalidades involucradas**: Edición de página, Validación de URL.

### Escenario 34: Crear Post con Tags Repetidos
- **Descripción**: Asignar múltiples veces el mismo tag a un post durante su creación.
- **Funcionalidades involucradas**: Creación de post, Gestión de tags.

### Escenario 35: Publicar Post con Enlaces Rotos
- **Descripción**: Incluir enlaces que no funcionan o llevan a páginas de error en el cuerpo del post.
- **Funcionalidades involucradas**: Creación de post, Validación de enlaces.

### Escenario 36: Crear un Post con Code Injection Válido
- **Descripción**: Crear un post incluyendo un script o código válido en la sección de "Code Injection" y verificar su funcionamiento.
- **Funcionalidades involucradas**: Creación de post, Inyección de código.

### Escenario 37: Uso de Caracteres Especiales en Títulos de Posts
- **Descripción**: Crear un post cuyo título contenga caracteres especiales no permitidos.
- **Funcionalidades involucradas**: Creación de post, Validación de título.

### Escenario 38: Introducir HTML o Scripts en el Contenido del Post
- **Descripción**: Incluir código HTML o scripts en el cuerpo de un post para probar la seguridad del sistema.
- **Funcionalidades involucradas**: Creación/edición de post, Validación de seguridad en contenido.

### Escenario 39: Crear un Post con Code Injection Inválido
- **Descripción**: Intentar crear un post agregando un script o código inválido en la sección de "Code Injection" y verificar cómo el sistema responde.
- **Funcionalidades involucradas**: Creación de post, Validación de inyección de código.

### Escenario 40: Crear un Post y Utilizar Caracteres no Convencionales en el Contenido
- **Descripción**: Crear un post e incluir en su contenido caracteres no convencionales o poco comunes.
- **Funcionalidades involucradas**: Creación de post, Gestión de contenido.

### Escenario 41: Crear una Página con Excerpt Normal
- **Descripción**: Crear una página estática incluyendo un excerpt de longitud normal y verificar su correcta visualización.
- **Funcionalidades involucradas**: Creación de página estática, Gestión de excerpt.

### Escenario 42: Asignación de Tags Largos a un Post
- **Descripción**: Crear un post y asignarle tags con una longitud cercana o igual al límite máximo permitido.
- **Funcionalidades involucradas**: Creación de post, Asignación de tags, Validación de longitud de tags.

### Escenario 43: Crear Post con URL Externas no Válidas
- **Descripción**: Incluir URLs externas no válidas o inaccesibles en el cuerpo de un post.
- **Funcionalidades involucradas**: Creación de post, Validación de enlaces externos.

### Escenario 44: Crear Página Estática con Título Demasiado Largo
- **Descripción**: Intentar crear una página estática con un título que exceda el límite de caracteres permitido.
- **Funcionalidades involucradas**: Creación de página estática, Validación de longitud de título.

### Escenario 45: Crear una Página con Excerpt Muy Largo
- **Descripción**: Intentar crear una página estática con un excerpt que exceda la longitud máxima permitida y verificar cómo lo maneja el sistema.
- **Funcionalidades involucradas**: Creación de página estática, Validación de longitud de excerpt.

### Escenario 46: Crear un Post con Contenido que Exceda el Límite Máximo
- **Descripción**: Crear un post con un cuerpo de texto que exceda el límite de caracteres o palabras establecido por el sistema.
- **Funcionalidades involucradas**: Creación de post, Validación de longitud de contenido.

### Escenario 47: Programar Publicación para Fecha Inexistente
- **Descripción**: Intentar programar la publicación de un post para una fecha inexistente.
- **Funcionalidades involucradas**: Programación de publicación de post, Validación de fecha.

### Escenario 48: Crear una Página con Code Injection Válido
- **Descripción**: Crear una página estática incluyendo un script o código válido en la sección de "Code Injection" y verificar su funcionamiento.
- **Funcionalidades involucradas**: Creación de página estática, Inyección de código.

### Escenario 49: Crear Post con Uso Excesivo de Negritas o Itálicas
- **Descripción**: Crear un post utilizando un uso excesivo de formatos como negritas o itálicas en todo el contenido.
- **Funcionalidades involucradas**: Creación de post, Formateo de texto.

### Escenario 50: Exportar Lista de Miembros Sin Ningún Miembro Presente
- **Descripción**: Intentar exportar la lista de miembros cuando no hay miembros registrados.
- **Funcionalidades involucradas**: Exportación de lista de miembros, Validación de datos para exportación.

### Escenario 51: Cambio Masivo de Tags en Múltiples Posts
- **Descripción**: Seleccionar varios posts y cambiar o eliminar sus tags de forma masiva.
- **Funcionalidades involucradas**: Edición masiva de posts, Gestión de tags.

### Escenario 52: Crear un Post y Asignar un Tag No Existente
- **Descripción**: Intentar asignar a un post un tag que no ha sido creado previamente en el sistema.
- **Funcionalidades involucradas**: Creación de post, Asignación y validación de tags.

### Escenario 53: Incluir Caracteres Especiales en URLs de Páginas Estáticas
- **Descripción**: Crear o editar una página estática incluyendo caracteres especiales en su URL.
- **Funcionalidades involucradas**: Creación/edición de página, Validación de URL.

### Escenario 54: Publicar Post con Títulos de Sección Repetidos
- **Descripción**: Crear un post que contenga múltiples secciones con el mismo título.
- **Funcionalidades involucradas**: Creación de post, Organización de contenido.

### Escenario 55: Crear una Página con Code Injection Inválido
- **Descripción**: Intentar crear una página estática agregando un script o código inválido en la sección de "Code Injection" y verificar cómo el sistema responde.
- **Funcionalidades involucradas**: Creación de página estática, Validación de inyección de código.

### Escenario 56: Editar un Post y Cambiar su URL Slug a una Ya Existente
- **Descripción**: Editar la URL (slug) de un post para que coincida con la URL de otro post existente.
- **Funcionalidades involucradas**: Edición de post, Gestión de URL slug.

### Escenario 57: Crear un Post y Agregar Enlaces Internos Rotos
- **Descripción**: Incluir enlaces internos en un post que no conducen a ninguna página o recurso válido dentro del sitio.
- **Funcionalidades involucradas**: Creación de post, Validación de enlaces internos.

### Escenario 58: Programar Publicación de Post en Fecha con Formato Incorrecto
- **Descripción**: Intentar programar un post ingresando la fecha de publicación en un formato no reconocido por el sistema.
- **Funcionalidades involucradas**: Programación de publicación de post, Validación de formato de fecha.

### Escenario 59: Crear Página Estática con Contenido Excesivamente Largo
- **Descripción**: Intentar crear una página estática cuyo contenido exceda los límites establecidos por el sistema.
- **Funcionalidades involucradas**: Creación de página estática, Validación de longitud de contenido.

### Escenario 60: Editar Miembro y Asignarle Información de Contacto Inválida
- **Descripción**: Cambiar la información de contacto de un miembro a un formato inválido.
- **Funcionalidades involucradas**: Edición de miembro, Validación de información de contacto.

## Escenarios con generación de datos aleatorios (faker.js) - Kraken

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

## Escenarios con datos a priori - Kraken

### Escenario 81:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 82:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 83:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 84:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 85:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 86:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 87:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 88:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 89:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 90:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 91:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 92:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 93:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 94:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 95:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 96:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 97:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 98:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 99:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 100:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 101:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 102:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 103:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 104:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 105:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 106:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 107:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 108:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 109:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 110:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 111:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 112:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 113:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 114:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 115:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 116:
- **Descripción**: 
- **Funcionalidades involucradas**: 

## Escenarios con generación dinámica de datos (API - Mockaroo) - Kraken

### Escenario 117:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 118:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 119:
- **Descripción**: 
- **Funcionalidades involucradas**: 

### Escenario 120:
- **Descripción**: 
- **Funcionalidades involucradas**: 