## Estrategia de datos a priori

Para la estrategia de generación de datos a priori diseñamos y construimos un conjunto de datos con los cuales alimentar nuestras pruebas automatizadas con Kraken. Para crear este conjunto de datos identificamos varios tipos de datos inválidos para cada uno de los campos de texto, teniendo en cuenta: 

1. Limites de los campos de texto, 
2. tipos de datos de entrada, 
3. formato de los datos de entrada,
4. campos vacíos y caracteres especiales. 

Posteriormente construimos los escenarios de prueba de tipo `Scenario Outline` y los alimentamos con la base de datos construida previamente, ingresando estos datos como _Examples_ en cada archivo `.feature` y validamos los resultados obtenidos de cada uno de ellos para finalmente reportar las incidencias encontradas.

## Estrategia de datos pseudoaleatorios generados dinámicamente (API)

### Kraken

Se utiliza la API de Mockaroo para integrar esta herramienta de generación de datos con Kraken. Se utiliza únicamente en los escenarios 119 y 120 por la complejidad que representó el integrar Mockaroo con Kraken.

Dentro de `step.js` se creó una función denominada `getContent()` la cual hace un pull de datos a través de la API generada en [la sección de Mock APIs](https://mockaroo.com/apis/new).

## Estrategia de datos aleatorios (faker.js)

### Kraken

Para la estrategia de datos aleatorios en Kraken se utilizó la librería `faker.js` la cual utilizamos a través de los escenarios 61 a 80 para la inserción de datos en los diferentes elementos de entrada de información.

En el archivo `step.js` ubicado en `Kraken/features/web/step_definitions/` se puede evidenciar el uso amplio que se da de la librería `faker`. A continuación se da un ejemplo de los métodos utilizados según el tipo de información requerida.

* Para la generación de títulos: `faker.lorem.lines(1)`
* Para la generación de párrafos: `faker.lorem.paragraphs()`
* Para la generación de nombres de miembros: `faker.person.fullName()`
* Para la generación de email de miembros: `faker.internet.email()`
* Para la generación de notas de miembros y descripción de tags: `faker.lorem.sentence(10)`
* Para la generación de código de color: `faker.animal.bird()`
* Para la generación de nombres de tags: `faker.string.numeric(6)`

De esta forma garantizamos variedad y relativa cercanía a datos reales para la información ingresada dentro de la aplicación bajo pruebas. Esta estrategia de generación de datos se caracteriza por su facilidad de integración con la herramienta Kraken ya que la intervención por parte del tester es reducida al mínimo luego de defiinirse los métodos en el archivo `step.js`.
