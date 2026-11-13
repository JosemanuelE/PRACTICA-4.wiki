# Sprints del proyecto

## 1. Organización general

El desarrollo del proyecto se organizó en **cuatro sprints de dos semanas cada uno**, para un periodo total de ocho semanas.

El trabajo se concentró principalmente en el desarrollo del **cuestionario de autoevaluación** y el **apartado de evaluación**, que constituyen el flujo central de Pymes Seguras.

La siguiente descripción presenta la distribución funcional de los cuatro sprints de acuerdo con el alcance del proyecto. No se asignan fechas específicas porque no están registradas en la documentación técnica disponible.

## 2. Resumen de sprints

| Sprint | Duración | Enfoque principal |
|---|---:|---|
| Sprint 1 | 2 semanas | Estructura del cuestionario y captura de información de la empresa. |
| Sprint 2 | 2 semanas | Interacción del cuestionario, respuestas y validación de completitud. |
| Sprint 3 | 2 semanas | Lógica de evaluación, cálculo de puntajes y clasificación del riesgo. |
| Sprint 4 | 2 semanas | Presentación de resultados e integración del diagnóstico con el resto de la plataforma. |

## 3. Sprint 1 – Estructura del cuestionario

**Duración:** 2 semanas.

**Objetivo:** establecer la estructura inicial del módulo de diagnóstico y definir la información que debe recopilarse de la empresa.

**Alcance funcional:**
- Estructura del apartado de diagnóstico.
- Incorporación de los datos de la empresa.
- Definición de los campos de nombre, sector y tamaño.
- Organización del cuestionario de once preguntas.
- Asignación de pesos a las preguntas, cuya suma corresponde a 100.

**Resultado del sprint:** estructura del cuestionario y captura de los datos de contexto empresarial.

## 4. Sprint 2 – Respuestas e interacción del cuestionario

**Duración:** 2 semanas.

**Objetivo:** desarrollar la interacción del usuario con el cuestionario y controlar el diligenciamiento de las preguntas.

**Alcance funcional:**
- Incorporación de las opciones de respuesta Sí, Parcial y No.
- Registro de las respuestas seleccionadas durante el diligenciamiento.
- Actualización del indicador de progreso.
- Validación de preguntas respondidas.
- Restricción de finalización cuando existen respuestas faltantes.

**Resultado del sprint:** flujo de diligenciamiento del cuestionario y validación de su completitud.

## 5. Sprint 3 – Lógica de evaluación

**Duración:** 2 semanas.

**Objetivo:** implementar el procesamiento de las respuestas para obtener los indicadores del diagnóstico.

**Alcance funcional:**
- Asignación del valor numérico a cada respuesta.
- Aplicación de los pesos de las preguntas.
- Cálculo del puntaje de seguridad.
- Cálculo del puntaje de riesgo.
- Clasificación del riesgo en bajo, moderado, alto o crítico.
- Identificación del punto débil según las respuestas.

**Resultado del sprint:** lógica de evaluación que transforma las respuestas del cuestionario en indicadores de seguridad y riesgo.

## 6. Sprint 4 – Resultados e integración del diagnóstico

**Duración:** 2 semanas.

**Objetivo:** presentar los resultados de la evaluación e integrar el diagnóstico con las funciones de persistencia y consulta de la plataforma.

**Alcance funcional:**
- Presentación del puntaje de seguridad y riesgo.
- Presentación del nivel de riesgo.
- Visualización del punto débil identificado.
- Envío del diagnóstico al backend cuando el usuario está autenticado.
- Almacenamiento del diagnóstico asociado al usuario.
- Consulta de diagnósticos anteriores mediante el historial.

**Resultado del sprint:** flujo de diagnóstico desde el diligenciamiento hasta la presentación del resultado y su almacenamiento cuando existe autenticación.

## 7. Relación entre los sprints y el flujo principal

```text
SPRINT 1
Estructura del cuestionario
y datos de la empresa
        |
        v
SPRINT 2
Respuestas, progreso
y validación de completitud
        |
        v
SPRINT 3
Cálculo de seguridad,
riesgo y punto débil
        |
        v
SPRINT 4
Presentación de resultados
e integración con la plataforma
```

## 8. Resultado global

Los cuatro sprints, con una duración de dos semanas cada uno, se orientaron principalmente a construir el flujo de autoevaluación de Pymes Seguras. El cuestionario recopila las prácticas de seguridad de la empresa y el apartado de evaluación procesa las respuestas para generar puntajes, clasificación de riesgo y un punto débil.

El resultado se complementa con la posibilidad de almacenar el diagnóstico para usuarios autenticados y consultar posteriormente su historial.