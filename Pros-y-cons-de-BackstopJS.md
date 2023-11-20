# Uso de BackstopJS: Pros y Contras Basados en la Experiencia Práctica

## Introducción
Este documento detalla los pros y contras de usar BackstopJS, basados en la experiencia adquirida al realizar 5 escenarios de prueba de regresión visual en la aplicación Ghost. Las pruebas de regresión visual consiste en ejecutar una misma suite de pruebas sobre dos versiones diferentes del aplicativo, donde el objetivo es asegurar que la calidad del sistema no empeora al realizar modificaciones sobre el mismo.

## Contras
1. **Dificultad para ejecutar scripts de forma nativa**: Las pruebas se deben correr previamente y se debe organizar la información de las capturas de pantalla de tal forma que BackstopJS los pueda reconocer y realizar la comparación

2. **Medida del error**: No es sencillo determinar un porcentaje adecuado para un resultado positivo de la prueba, en casos de versiones muy distantes como en nuestro caso, la interfaz presenta nuevos elementos que no necesariamiente sea fallos del aplicativo.

3. **Dificultad para configurar la ejecución de la herramienta**: La configuración de BackstopJS para la ejecución de pruebas en un entorno local presenta muchos errores y se deben formatear en repetidas ocasiones las rutas y archivos requiridos para su ejecución.



## Pros
1. **Reporte de resultados**: El reporte de resultados de BackstopJS permite identificar de forma rápida y clara los motivos por los cuales la ejecución no ha superado la prueba, lo que permite a los ingenieros determinar si este cambio en la interfaz representa o no un error en el sistema.

2. **Fácil instalación en diferentes ambientes de ejecución**: A diferencia de otras herramientas para realizar y ejecutar pruebas, BackstopJS es compatible con gran cantidad de ambientes de ejecución y en ningún caso tuvimos inconvenientes para desplegarla.

3. **Documentación Amplia y Comunidad Activa**: A lo largo de nuestras pruebas, la documentación detallada y la comunidad activa de Cypress fueron recursos valiosos para resolver problemas y aprender mejores prácticas.

## Conclusión
# Uso de Cypress: Pros y Contras Basados en la Experiencia Práctica

## Introducción
Este documento detalla los pros y contras de usar Cypress, basados en la experiencia adquirida al realizar 20 escenarios de prueba end-to-end (E2E) en la aplicación Ghost. A lo largo de estas pruebas, que incluyeron crear y modificar posts, crear páginas y tags, y agregar miembros, hemos obtenido insights valiosos sobre la herramienta.

## Contras
1. **Pruebas Inestables (Flaky Tests)**: Durante la ejecución de las pruebas, nos dimos cuenta de que Cypress puede generar pruebas inestables o "flaky". Estos resultados inconsistentes, que alternan entre éxito y fracaso sin cambios en el código, pueden atribuirse a la dinámica de las aplicaciones web modernas y a problemas de sincronización.

2. **Curva de Aprendizaje**: A través de nuestra experiencia, identificamos que los usuarios necesitan invertir tiempo considerable en aprender a usar Cypress. Esta curva de aprendizaje puede ser especialmente desafiante para quienes son nuevos en las pruebas automatizadas.

3. **Diseño de Pruebas Lento para Software Complejo**: Observamos que el proceso de diseño de pruebas en Cypress puede ser lento y complicado para aplicaciones complejas. Se requiere un entendimiento profundo del software para crear casos de prueba efectivos.

4.

## Pros
1. **Interfaz de Usuario Intuitiva**: Una de las ventajas evidentes durante nuestras pruebas fue la interfaz gráfica amigable de Cypress, que facilita la visualización y seguimiento en tiempo real de las pruebas, siendo de gran ayuda para la depuración y análisis.

2. **Automatización Eficiente para Pruebas E2E**: A través de nuestras pruebas, comprobamos que Cypress está optimizado para pruebas E2E, lo que permite una automatización eficiente y efectiva de los flujos de usuario en aplicaciones web.

3. **Documentación Amplia y Comunidad Activa**: A lo largo de nuestras pruebas, la documentación detallada y la comunidad activa de Cypress fueron recursos valiosos para resolver problemas y aprender mejores prácticas.

## Conclusión
BackstopJS es una herramienta poderosa para realizar pruebas de regresión visual en el desarrollo de software, ofreciendo una serie de beneficios significativos. Uno de los principales pros de BackstopJS es su capacidad para detectar visualmente cualquier cambio no deseado en la interfaz de usuario, permitiendo a los desarrolladores identificar rápidamente posibles problemas de regresión. Además, la automatización de las pruebas visuales proporciona una mayor eficiencia en comparación con las pruebas manuales, ya que puede ejecutarse de manera rápida y repetitiva sin intervención humana. Esto resulta especialmente valioso en entornos de desarrollo ágiles, donde los ciclos de lanzamiento son cortos y la velocidad es esencial.

No obstante, el uso de pruebas de regresión visual también presenta algunos desafíos y contras. En primer lugar, las pruebas visuales pueden generar falsos positivos o falsos negativos, ya que las variaciones mínimas en la presentación pueden activar alertas innecesarias o pasar por alto problemas importantes. Además, el mantenimiento de casos de prueba visual puede ser exigente, ya que cualquier cambio en la interfaz de usuario podría requerir ajustes en múltiples pruebas. La complejidad visual y la necesidad de un ambiente estable para obtener resultados precisos son otros aspectos a considerar al incorporar pruebas de regresión visual en un flujo de trabajo de desarrollo de software.