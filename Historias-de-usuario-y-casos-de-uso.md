# Historias de usuario y casos de uso

## 1. Historias de usuario

### HU-01 Registro de usuario
**Como** visitante, **quiero** crear una cuenta y aceptar las políticas, **para** acceder a funciones personalizadas.

**Criterios de aceptación:**
- Solicita nombre, correo y contraseña.
- Valida formato y longitud.
- Exige aceptación de políticas.
- Rechaza correo duplicado.
- Crea una cuenta pendiente de verificación.

**Prioridad/estado:** Alta · Implementada.

### HU-02 Verificar correo
**Como** usuario nuevo, **quiero** verificar mi correo mediante un enlace, **para** habilitar mi cuenta.

**Criterios de aceptación:** genera un token con vigencia; acepta token válido; rechaza token inválido, vencido o usado; comunica el resultado.

**Prioridad/estado:** Alta · Implementada.

### HU-03 Iniciar sesión
**Como** usuario, **quiero** iniciar sesión con mis credenciales, **para** acceder a funciones privadas.

**Criterios de aceptación:** credenciales válidas generan JWT; una cuenta no verificada no ingresa; los fallos actualizan el contador y pueden activar bloqueo.

**Prioridad/estado:** Alta · Implementada.

### HU-04 Recuperar contraseña
**Como** usuario, **quiero** solicitar un enlace de recuperación, **para** recuperar el acceso.

**Criterios de aceptación:** no revela si el correo existe; el token expira y se usa una vez; la nueva contraseña cumple la longitud mínima.

**Prioridad/estado:** Alta · Implementada.

### HU-05 Completar diagnóstico
**Como** usuario, **quiero** responder preguntas sobre seguridad, **para** conocer la situación de mi empresa.

**Criterios de aceptación:** muestra once preguntas; acepta Sí, Parcial o No; indica progreso; no finaliza incompleto; permite datos de empresa.

**Prioridad/estado:** Alta · Implementada.

### HU-06 Consultar resultado
**Como** usuario, **quiero** conocer mi puntaje y nivel de riesgo, **para** identificar el estado de mis prácticas.

**Criterios de aceptación:** calcula puntaje ponderado; riesgo complementario; clasifica cuatro niveles; muestra punto débil.

**Prioridad/estado:** Alta · Frontend.

### HU-07 Guardar diagnóstico
**Como** usuario autenticado, **quiero** guardar el resultado, **para** consultarlo después.

**Criterios de aceptación:** exige autenticación; guarda respuestas, puntajes y fecha; asocia el registro al usuario; valida datos.

**Prioridad/estado:** Alta · Implementada.

### HU-08 Consultar historial
**Como** usuario, **quiero** consultar diagnósticos anteriores, **para** comparar resultados.

**Criterios de aceptación:** muestra solo registros propios; presenta fecha y puntajes; ordena cronológicamente; impide acceso ajeno.

**Prioridad/estado:** Alta · Implementada.

### HU-09 Obtener recomendaciones
**Como** usuario, **quiero** recibir recomendaciones según mis respuestas, **para** saber qué reforzar.

**Criterios de aceptación:** relaciona respuestas con recomendaciones; Sí genera mantenimiento, Parcial refuerzo y No implementación; muestra pasos.

**Prioridad/estado:** Alta · Frontend.

### HU-10 Consultar checklist
**Como** usuario, **quiero** consultar tareas del plan, **para** organizar mejoras.

**Criterios de aceptación:** agrupa tareas; expande detalle; muestra avance; conserva progreso local y permite reiniciarlo.

**Prioridad/estado:** Alta · Parcial.

### HU-11 Registrar evidencia
**Como** usuario, **quiero** registrar evidencia textual de una tarea, **para** dejar constancia del cambio.

**Criterios de aceptación:** valida pertenencia del diagnóstico; evidencia de 20 a 400 caracteres; rechaza texto trivial; persiste y permite consultar. La integración con la interfaz y la validación de IDs están pendientes.

**Prioridad/estado:** Media · API parcial.

### HU-12 Visualizar evolución
**Como** usuario, **quiero** visualizar la evolución de puntajes, **para** identificar mejoras.

**Criterios de aceptación:** consulta diagnósticos propios; muestra gráfica temporal, variación y punto débil; informa si no hay datos.

**Prioridad/estado:** Media · Implementada.

### HU-13 Consultar cursos
**Como** usuario, **quiero** consultar cursos, videos y documentos, **para** fortalecer conocimientos.

**Criterios de aceptación:** presenta catálogo; los cursos pueden tener videos y archivos; el flujo completo de consulta y descarga debe validarse.

**Prioridad/estado:** Media · Parcial.

### HU-14 Consultar normativa
**Como** visitante o usuario, **quiero** consultar información legal, **para** conocer referencias aplicables.

**Criterios de aceptación:** presenta contenido normativo, privacidad y términos. La vigencia jurídica requiere revisión.

**Prioridad/estado:** Media · Frontend.

### HU-15 Consultar comunidad
**Como** visitante, **quiero** consultar publicaciones, **para** conocer experiencias.

**Criterios de aceptación:** lista publicaciones visibles; filtra por categoría; busca texto; pagina resultados; abre detalle.

**Prioridad/estado:** Media · Implementada.

### HU-16 Administrar publicaciones
**Como** usuario, **quiero** crear, editar y eliminar mis publicaciones, **para** compartir experiencias.

**Criterios de aceptación:** exige autenticación; valida límites; solo el autor modifica; aplica eliminación lógica.

**Prioridad/estado:** Media · Implementada.

### HU-17 Comentar y responder
**Como** usuario, **quiero** comentar y responder, **para** participar en conversaciones.

**Criterios de aceptación:** valida longitud; comenta publicaciones visibles; responde a un comentario principal; solo el autor edita o elimina.

**Prioridad/estado:** Media · Implementada.

### HU-18 Reportar contenido
**Como** usuario, **quiero** reportar contenido inapropiado, **para** solicitar revisión.

**Criterios de aceptación:** reporta tema o comentario visible; exige motivo; detalle opcional; evita duplicados.

**Prioridad/estado:** Media · Implementada.

### HU-19 Administrar cursos
**Como** administrador, **quiero** crear, editar y eliminar cursos, **para** mantener el catálogo.

**Criterios de aceptación:** solo admin; título obligatorio; modifica datos y administra recursos.

**Prioridad/estado:** Media · Implementada.

### HU-20 Administrar recursos
**Como** administrador, **quiero** agregar o eliminar videos y documentos, **para** mantener materiales.

**Criterios de aceptación:** video requiere URL; archivo usa mecanismo de carga; asocia recursos a un curso; permite eliminarlos.

**Prioridad/estado:** Media · Implementada.

### HU-21 Moderar comunidad
**Como** administrador, **quiero** revisar reportes y gestionar contenido, **para** mantener una comunidad segura.

**Criterios de aceptación:** consulta reportes; oculta contenido; descarta reportes; consulta contenido oculto y restaura.

**Prioridad/estado:** Media · Implementada.

### HU-22 Consultar auditoría
**Como** administrador, **quiero** consultar registros, **para** conocer eventos relevantes.

**Criterios de aceptación:** solo admin accede; muestra acción y fecha; presenta usuario, IP y agente cuando existan.

**Prioridad/estado:** Media · Implementada.

## 2. Casos de uso

| ID | Caso de uso | Actor | Resultado |
|---|---|---|---|
| CU-01 | Registrarse | Visitante | Cuenta pendiente de verificación. |
| CU-02 | Verificar correo | Usuario | Cuenta verificada. |
| CU-03 | Iniciar sesión | Usuario | JWT emitido. |
| CU-04 | Recuperar contraseña | Usuario | Contraseña restablecida. |
| CU-05 | Realizar diagnóstico | Usuario | Resultado calculado. |
| CU-06 | Guardar diagnóstico | Usuario autenticado | Diagnóstico persistido. |
| CU-07 | Consultar historial | Usuario autenticado | Diagnósticos propios listados. |
| CU-08 | Consultar plan de acción | Usuario | Recomendaciones y tareas presentadas. |
| CU-09 | Registrar evidencia | Usuario autenticado | Evidencia registrada; integración UI pendiente. |
| CU-10 | Consultar evolución | Usuario | Indicadores históricos. |
| CU-11 | Consultar cursos | Visitante/usuario | Catálogo consultado. |
| CU-12 | Consultar normativa | Visitante/usuario | Información presentada. |
| CU-13 | Consultar comunidad | Visitante | Publicaciones consultadas. |
| CU-14 | Publicar tema | Usuario autenticado | Tema creado. |
| CU-15 | Comentar tema | Usuario autenticado | Comentario creado. |
| CU-16 | Reportar contenido | Usuario autenticado | Reporte creado. |
| CU-17 | Administrar cursos | Administrador | Curso o recurso actualizado. |
| CU-18 | Moderar contenido | Administrador | Contenido moderado. |
| CU-19 | Consultar auditoría | Administrador | Eventos consultados. |

## 3. Procedimiento principal: realizar diagnóstico (CU-05)

**Actor:** usuario.

**Precondición:** acceso a la página de diagnóstico. Para persistir el resultado, el usuario debe estar autenticado.

**Flujo principal:**
1. El sistema presenta los datos de empresa y las preguntas.
2. El usuario completa los datos opcionales de empresa.
3. El usuario responde las once preguntas.
4. El sistema actualiza el indicador de avance.
5. El usuario finaliza el cuestionario.
6. El sistema calcula seguridad, riesgo, nivel y punto débil.
7. Si existe una sesión autenticada, el frontend envía el resultado.
8. El backend valida y almacena la información.
9. El sistema presenta el resultado.

**Flujos alternativos:**
- Si faltan respuestas, el sistema no permite finalizar.
- Si no existe sesión, el resultado se muestra, pero no se persiste.
- Si falla la API, el sistema informa que no fue posible guardar el resultado.

**Postcondición:** si la operación es exitosa, existe un diagnóstico asociado al usuario.
