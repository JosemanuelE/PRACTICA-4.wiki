# Cuestionario y evaluación de ciberseguridad

## 1. Propósito

El cuestionario permite recopilar información sobre las prácticas de seguridad de una empresa y generar un diagnóstico orientativo sobre su nivel de seguridad y riesgo.

## 2. Datos de la empresa

El formulario contempla los siguientes datos:

- Nombre de la empresa.
- Sector económico.
- Tamaño de la empresa.

Los sectores identificados son: comercio, servicios, manufactura, alimentos, tecnología, construcción, transporte, salud, educación y otro.

Los tamaños contemplados son: micro, pequeña y mediana.

## 3. Estructura del cuestionario

- El cuestionario contiene once preguntas.
- Cada pregunta tiene un peso asignado.
- La suma de los pesos de las preguntas es 100.
- Las respuestas permitidas son **Sí**, **Parcial** y **No**.
- El sistema impide finalizar mientras existan preguntas sin responder.
- La interfaz actualiza el progreso conforme se completan las respuestas.

## 4. Valores de las respuestas

| Respuesta | Valor aplicado |
|---|---:|
| Sí | 1 (100 % del peso) |
| Parcial | 0,5 (50 % del peso) |
| No | 0 (0 % del peso) |

## 5. Procedimiento de evaluación

1. El usuario accede al módulo de diagnóstico.
2. El sistema presenta los datos de empresa y las once preguntas.
3. El usuario diligencia los datos de empresa.
4. El usuario selecciona una respuesta para cada pregunta.
5. El sistema actualiza el avance del cuestionario.
6. Al intentar finalizar, se verifica que todas las preguntas tengan respuesta.
7. El sistema calcula el puntaje ponderado de seguridad.
8. Se calcula el puntaje de riesgo como complemento de seguridad.
9. Se determina el nivel de riesgo.
10. Se identifica el punto débil.
11. Se presenta el resultado al usuario.
12. Si el usuario está autenticado, el frontend envía el diagnóstico al backend para su almacenamiento.

## 6. Fórmulas de evaluación

Sea:

- \(P_i\): peso asignado a la pregunta \(i\).
- \(R_i\): valor numérico de la respuesta de la pregunta \(i\).

El valor de \(R_i\) es 1 para Sí, 0,5 para Parcial y 0 para No.

**Puntaje de seguridad:**

\[
Seguridad = round\left(\frac{\sum(P_i \times R_i)}{\sum P_i}\times 100\right)
\]

**Puntaje de riesgo:**

\[
Riesgo = 100 - Seguridad
\]

La suma de los pesos es 100.

## 7. Clasificación del riesgo

| Puntaje de riesgo | Nivel |
|---:|---|
| 80–100 | Bajo |
| 55–79 | Moderado |
| 30–54 | Alto |
| 0–29 | Crítico |

## 8. Identificación del punto débil

El sistema prioriza las respuestas **No** para identificar el punto débil. Si no existen respuestas No, considera las respuestas **Parcial**.

## 9. Presentación y almacenamiento del resultado

El resultado muestra el puntaje de seguridad, el puntaje de riesgo, la clasificación y el punto débil identificado.

- Con sesión autenticada: el frontend envía el resultado y el backend valida y almacena el diagnóstico.
- Sin sesión: el resultado se presenta, pero no se guarda en la cuenta.
- Si ocurre un error en la API: se informa que el resultado no pudo guardarse.

## 10. Estado técnico del cálculo

El cálculo del puntaje, el riesgo, la clasificación y el punto débil se realiza en el frontend. El backend valida el rango recibido, pero no recalcula el resultado a partir de las respuestas.

En la inspección del código se identificó que el cálculo del lado del cliente puede afectar la integridad del resultado enviado. Por tanto, el estado documentado distingue el cálculo como funcionalidad de frontend y el almacenamiento como operación respaldada por API.
