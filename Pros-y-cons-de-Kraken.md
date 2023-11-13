# Uso de Kraken: Pros y Contras Basados en la Experiencia Práctica

## Introducción
Este documento detalla los pros y contras de usar Kraken, basados en la experiencia adquirida al realizar 20 escenarios de prueba end-to-end (E2E) en la aplicación bajo pruebas Ghost. A lo largo de estas pruebas, que incluyeron crear y modificar posts, crear páginas y tags, y agregar miembros, hemos obtenido conocimientos esenciales sobre la herramienta y sus características.

## Contras
1. **Complejidad en creación de scripts tipo step.js**: durante la creación de las pruebas nos dimos cuenta de que la escritura de los steps en JavaScript requieren de un considerable tiempo para finalizarse ya que se debe revisar minuciosamente la estructura HTML y CSS de la aplicación bajo pruebas para definir las funciones en Kraken. Así mismo, los navegadores no siempre arrojan los selectores CSS correctos, dificultando más la creación de los step.js.

2. **Instalación y configuración compleja**: para la instalación y configuración adecuada de Kraken se requirió la revisión de los siguientes recursos

* [Repositorio oficial](https://github.com/TheSoftwareDesignLab/Kraken)  
* [Documentación adicional del repositorio](https://thesoftwaredesignlab.github.io/Kraken/)
* [(Ravelo et al., 2022)](https://thesoftwaredesignlab.github.io/Kraken/assets/pdfs/ravelo2022kraken.pdf)
* [Página para la instalación de Android Studio](https://developer.android.com/codelabs/basic-android-kotlin-compose-install-android-studio#0)
* Hilos en Slack: misw4103-2023-15-pruebas-automatizadas-de-software

Esto dificulta de sobremanera la adopción de la herramienta al no existir un recurso centralizado que defina el proceso estándar de instalación y configuración de Kraken.

3. **Escasa documentación**: Observamos durante el diseño de pruebas en Kraken que la documentación es escasa en cuanto al uso de la herramienta, teniéndose que inferir el uso de muchas funcionalidades de esta.

4. **Curva de Aprendizaje**: A través de nuestra experiencia, identificamos que los usuarios necesitan invertir tiempo considerable en aprender a usar Kraken, especialmente en cuanto a la escritura de los steps y la instalación y configuración de la herramienta. Esta curva de aprendizaje puede ser especialmente desafiante para quienes son nuevos en las pruebas automatizadas.

## Pros
1. **Escritura sencilla de escenarios de prueba**: Una de las ventajas evidentes durante nuestras pruebas fue el uso de Gherkin por medio de Kraken, que facilita la escritura de los escenarios de prueba, siendo de gran ayuda para la depuración y análisis.

2. **Automatización Eficiente para Pruebas E2E**: A través de nuestras pruebas, comprobamos que Kraken es una herramienta madura para la ejecución de pruebas E2E, dando una ventaja en la automatización eficiente y efectiva de los flujos de usuario en aplicaciones web.

3. **Pocas pruebas inestables (Flaky Tests)**: se evidenciaron escasas pruebas que presentaran inestabilidad, aquellas que fueron inestables se debieron por el uso de ids dinámicos al momento de escribir las funciones incluidas en step.js, ya que estos id cambiaban según el navegador. Se utilizaron otros elementos de la estructura HTML para evitar este tipo de inestabilidad.

## Conclusión
Basados en nuestra experiencia, Kraken se destaca como una herramienta poderosa para pruebas E2E en aplicaciones web, ofreciendo ventajas significativas en eficiencia y nivel de detalle de las pruebas. Sin embargo, su complejidad en la instalación, configuración y uso, además de escasa documentación, la hacen una herramienta difícil de adoptar, requiriendo una cantidad de tiempo muy considerable para su dominio, más allá de este curso.