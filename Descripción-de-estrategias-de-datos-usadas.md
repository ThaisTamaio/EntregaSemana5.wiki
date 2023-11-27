## Estrategia de datos a priori

Para la estrategia de generación de datos a priori diseñamos y construimos un conjunto de datos con los cuales alimentar nuestras pruebas automatizadas con Kraken. Para crear este conjunto de datos identificamos varios tipos de datos inválidos para cada uno de los campos de texto, teniendo en cuenta: 

1. Limites de los campos de texto, 
2. tipos de datos de entrada, 
3. formato de los datos de entrada,
4. campos vacíos y caracteres especiales. 

Posteriormente construimos los escenarios de prueba y los alimentamos con la base de datos construida previamente, ingresando estos datos como _Examples_ en cada archivo `.feature` y validamos los resultados obtenidos de cada uno de ellos para finalmente reportar las incidencias encontradas.

## Estrategia de datos aleatorios (faker.js)

### Kraken

