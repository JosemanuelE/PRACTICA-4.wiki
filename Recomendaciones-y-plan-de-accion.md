# Recomendaciones y plan de acción

## 1. Propósito

El plan de acción convierte las respuestas del cuestionario en recomendaciones y tareas que orientan al usuario sobre las prácticas que debe mantener, reforzar o implementar.

## 2. Generación de recomendaciones

Las recomendaciones se relacionan con las preguntas y respuestas del diagnóstico.

| Respuesta | Enfoque de recomendación | Cantidad de tareas |
|---|---|---:|
| Sí | Mantener la práctica existente. | 1 |
| Parcial | Reforzar la práctica. | 2 |
| No | Implementar la práctica. | 3 |

Las tareas incluyen pasos y referencias de apoyo según el contenido definido en el frontend.

## 3. Procedimiento de consulta del plan

1. El usuario completa el cuestionario.
2. El sistema obtiene las respuestas del diagnóstico.
3. Se relacionan las respuestas con las recomendaciones correspondientes.
4. Se generan las tareas asociadas a cada pregunta.
5. El usuario consulta las tareas agrupadas.
6. El usuario puede expandir una tarea para consultar su detalle.
7. El usuario marca las tareas conforme avanza.
8. El sistema calcula y presenta el porcentaje de avance.

## 4. Checklist y almacenamiento del avance

El checklist permite marcar las tareas completadas y calcular el porcentaje de avance.

El avance del checklist se conserva en `localStorage` del navegador y puede reiniciarse desde la interfaz.

Este almacenamiento local no equivale al registro de evidencias en la base de datos y no sincroniza automáticamente el avance entre dispositivos.

## 5. Registro de evidencias

El backend dispone de operaciones para consultar y registrar evidencias asociadas a un diagnóstico.

**Reglas de validación identificadas:**
- La evidencia debe tener entre 20 y 400 caracteres.
- Debe corresponder a una tarea del diagnóstico del usuario.
- Se rechazan confirmaciones triviales y secuencias numéricas largas.
- El usuario solo puede consultar información de sus propios diagnósticos.

La integración completa de estas operaciones con la interfaz está pendiente de validar. También se identificó una diferencia entre los identificadores de tareas generados en frontend y los aceptados por el backend: el backend acepta identificadores terminados en `-1`, mientras que las tareas `-2` y `-3` generadas por el frontend presentan un rechazo.

## 6. Endpoints de progreso

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| GET | `/api/diagnostics/:id/progress` | Autenticado | Consultar evidencias de un diagnóstico. |
| POST | `/api/diagnostics/:id/progress` | Autenticado | Registrar evidencia. |

## 7. Estado funcional

| Elemento | Estado identificado |
|---|---|
| Recomendaciones según respuestas | Frontend |
| Generación de tareas según respuesta | Frontend |
| Visualización de pasos y referencias | Frontend |
| Marcado de tareas | Implementado |
| Cálculo de avance | Implementado |
| Persistencia del checklist | localStorage |
| Reinicio del checklist | Implementado |
| Consulta de evidencias | API implementada; UI pendiente |
| Registro de evidencias | API parcial; validación de IDs pendiente |
