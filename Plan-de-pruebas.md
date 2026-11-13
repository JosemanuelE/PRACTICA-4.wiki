 Plan de pruebas

## 1. Alcance

Los siguientes casos de prueba fueron definidos para validar los requerimientos identificados. La documentación de ingeniería inversa no afirma que estos casos hayan sido ejecutados.

## 2. Casos de prueba

| ID | Prueba | Entrada o acción | Resultado esperado |
|---|---|---|---|
| CP-01 | Registro válido | Datos válidos y correo nuevo. | Cuenta creada y token generado. |
| CP-02 | Registro sin políticas | `acceptedPolicies=false`. | Solicitud rechazada; cuenta no creada. |
| CP-03 | Correo duplicado | Correo ya registrado. | Registro rechazado. |
| CP-04 | Contraseña corta | Menos de ocho caracteres. | Validación rechaza. |
| CP-05 | Login correcto | Credenciales válidas y correo verificado. | JWT emitido. |
| CP-06 | Correo no verificado | Cuenta pendiente. | Acceso denegado. |
| CP-07 | Contraseña incorrecta | Credencial errónea. | Error y contador actualizado. |
| CP-08 | Token vencido | Token expirado. | Verificación rechazada. |
| CP-09 | Reset válido | Token vigente y contraseña válida. | Contraseña actualizada; token consumido. |
| CP-10 | Diagnóstico incompleto | Preguntas sin responder. | No permite finalizar. |
| CP-11 | Diagnóstico completo | Once respuestas válidas. | Puntaje y nivel presentados. |
| CP-12 | Puntaje máximo | Todas las respuestas Sí. | Seguridad 100; riesgo 0. |
| CP-13 | Puntaje mínimo | Todas las respuestas No. | Seguridad 0; riesgo 100. |
| CP-14 | Diagnóstico sin sesión | Evaluación sin JWT. | Resultado visible, no persistido. |
| CP-15 | Guardar diagnóstico | Solicitud autenticada válida. | Registro asociado al usuario. |
| CP-16 | Diagnóstico ajeno | Consultar ID de otro usuario. | Registro no revelado. |
| CP-17 | Recomendaciones | Respuestas Sí, Parcial y No. | Genera 1, 2 y 3 tareas respectivamente. |
| CP-18 | Checklist local | Marcar tarea y recargar. | Avance persiste en el mismo navegador. |
| CP-19 | Evidencia breve | Menos de 20 caracteres. | API rechaza. |
| CP-20 | Evidencia válida | Texto de 20 a 400 caracteres. | API acepta si la tarea pertenece al diagnóstico. |
| CP-21 | ID de tarea -2 | Enviar ID terminado en `-2`. | Actualmente se rechaza; defecto conocido. |
| CP-22 | Historial | Usuario con varios diagnósticos. | Lista cronológica propia. |
| CP-23 | Crear tema | Usuario autenticado y contenido válido. | Tema creado. |
| CP-24 | Editar tema ajeno | Modificar publicación ajena. | Operación rechazada. |
| CP-25 | Reporte duplicado | Reportar dos veces el mismo contenido. | Segundo reporte rechazado. |
| CP-26 | Moderación | Admin oculta publicación. | No aparece públicamente. |
| CP-27 | Acceso admin | Token de usuario normal. | Acceso denegado. |
| CP-28 | Crear curso | Admin envía título válido. | Curso creado. |
| CP-29 | Carga de archivo | Documento permitido. | Archivo y metadatos almacenados. |
| CP-30 | Auditoría | Admin consulta registros. | Logs disponibles. |

## 3. Relación con los módulos

| Módulo | Casos relacionados |
|---|---|
| Registro y autenticación | CP-01 a CP-09 |
| Cuestionario y evaluación | CP-10 a CP-16 |
| Recomendaciones y seguimiento | CP-17 a CP-21 |
| Historial | CP-22 |
| Comunidad | CP-23 a CP-25 |
| Administración | CP-26 a CP-30 |

## 4. Estado de ejecución

Los casos anteriores constituyen el plan de pruebas documentado. No se registra evidencia de ejecución ni resultados reales de pruebas en el documento fuente.
