# Estrategias de Pruebas Automatizadas en Kraken y Cypress

Este documento describe las estrategias de pruebas automatizadas implementadas para la plataforma Ghost, utilizando las herramientas Kraken y Cypress. Se enfoca en garantizar la funcionalidad y usabilidad a través de tres enfoques principales: datos a priori, datos pseudoaleatorios generados dinámicamente y escenarios aleatorios.

## 1. Estrategia de Datos a Priori

### Objetivo
Construir un conjunto de datos para alimentar pruebas automatizadas con Kraken, considerando:

- Límites de los campos de texto.
- Tipos y formatos de datos de entrada.
- Campos vacíos y caracteres especiales.

### Implementación
- Identificación de tipos de datos inválidos para cada campo.
- Construcción de escenarios de prueba `Scenario Outline`.
- Uso de datos como _Examples_ en archivos `.feature`.
- Validación de resultados y reporte de incidencias.

## 2. Estrategia de Datos Pseudoaleatorios Generados Dinámicamente

### Herramienta: Kraken con API de Mockaroo

- Uso limitado a escenarios 119 y 120 debido a la complejidad de integración.
- Función `getContent()` en `step.js` para extraer datos mediante la API de Mockaroo, disponible en [Mock APIs](https://mockaroo.com/apis/new).

## 3. Estrategia de Datos Aleatorios

### Herramienta: Kraken con faker.js

- Aplicación de `faker.js` en escenarios 61 a 80 para inserción de datos variados.
- Amplio uso de `faker.js` en `Kraken/features/web/step_definitions/step.js`.
- Ejemplos de métodos de `faker.js` para diferentes tipos de datos.
- Garantía de variedad y realismo en la información ingresada.

## 4. Estrategias de Pruebas End-to-End (E2E) en Ghost con Cypress

### Enfoque en Validación de Funcionalidad y Usabilidad

- Pruebas centradas en flujos críticos del usuario.
- Uso de datos generados en tiempo real durante la ejecución de la prueba (Online).

### Escenario Online con Generación de Datos en el Momento del Test

#### Implementación en Cypress para Ghost

- **Generación de Datos Dinámica:** A diferencia de Kraken, en Cypress generamos datos en el momento de la ejecución de las pruebas, asegurando un enfoque más dinámico y adaptable a diferentes situaciones.
- **Validación de Funcionalidades Clave:** Centrándonos en aspectos esenciales de la plataforma como la creación de contenido, la gestión de usuarios y la personalización de ajustes.
- **Simulación de Diversos Comportamientos de Usuario:** Empleamos datos generados al instante para simular múltiples formas de interacción de los usuarios con la plataforma.
- **Pruebas de Resiliencia y Adaptabilidad:** Evaluamos cómo Ghost maneja entradas inesperadas o desafiantes, incluyendo datos de prueba variados y complejos generados en el momento.

La aplicación de estas estrategias en Cypress proporciona una cobertura de pruebas completa y efectiva, permitiendo evaluar el rendimiento y la funcionalidad de Ghost en un entorno dinámico y cambiante.
