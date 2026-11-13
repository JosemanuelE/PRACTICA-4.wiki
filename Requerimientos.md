# Requerimientos del sistema

## 1. Requerimientos funcionales

### 1.1 Cuentas y autenticación

| ID | Requerimiento | Prioridad | Estado |
|---|---|---|---|
| RF-01 | Registrar cuenta con nombre, correo y contraseña. | Alta | Implementado |
| RF-02 | Validar formato de correo y contraseña de mínimo ocho caracteres. | Alta | Implementado |
| RF-03 | Exigir aceptación de tratamiento de datos y términos. | Alta | Implementado |
| RF-04 | Impedir registro de correo existente. | Alta | Implementado |
| RF-05 | Almacenar contraseñas mediante hash seguro. | Alta | Implementado |
| RF-06 | Generar y enviar enlace de verificación. | Alta | Implementado |
| RF-07 | Verificar cuenta mediante token válido y vigente. | Alta | Implementado |
| RF-08 | Permitir reenvío de verificación. | Media | Implementado |
| RF-09 | Iniciar sesión con correo y contraseña. | Alta | Implementado |
| RF-10 | Impedir acceso a cuentas sin correo verificado. | Alta | Implementado |
| RF-11 | Emitir JWT al autenticar. | Alta | Implementado |
| RF-12 | Consultar datos de sesión autenticada. | Media | Implementado |
| RF-13 | Solicitar recuperación de contraseña por correo. | Alta | Implementado |
| RF-14 | Restablecer contraseña con token vigente y de un solo uso. | Alta | Implementado |
| RF-15 | Limitar solicitudes de autenticación por IP. | Alta | Implementado |
| RF-16 | Bloquear temporalmente intentos fallidos. | Alta | Implementado |

### 1.2 Diagnóstico y evaluación

| ID | Requerimiento | Prioridad | Estado |
|---|---|---|---|
| RF-17 | Presentar cuestionario de once preguntas. | Alta | Implementado |
| RF-18 | Permitir respuestas Sí, Parcial o No. | Alta | Implementado |
| RF-19 | Registrar nombre, sector y tamaño de empresa. | Media | Implementado |
| RF-20 | Impedir finalizar si faltan respuestas. | Alta | Implementado |
| RF-21 | Calcular puntaje ponderado de seguridad. | Alta | Frontend |
| RF-22 | Calcular riesgo como complemento del puntaje de seguridad. | Alta | Frontend |
| RF-23 | Clasificar riesgo bajo, moderado, alto o crítico. | Alta | Frontend |
| RF-24 | Identificar la categoría más débil. | Alta | Frontend |
| RF-25 | Guardar diagnóstico de usuario autenticado. | Alta | Implementado |
| RF-26 | Consultar historial propio. | Alta | Implementado |
| RF-27 | Ofrecer estadísticas públicas agregadas. | Media | Implementado |

### 1.3 Recomendaciones y seguimiento

| ID | Requerimiento | Prioridad | Estado |
|---|---|---|---|
| RF-28 | Generar recomendaciones según pregunta y respuesta. | Alta | Frontend |
| RF-29 | Presentar tareas distintas según Sí, Parcial o No. | Alta | Frontend |
| RF-30 | Mostrar pasos y referencias por tarea. | Media | Frontend |
| RF-31 | Marcar tareas y calcular porcentaje de avance. | Alta | Frontend |
| RF-32 | Conservar avance local del checklist. | Media | localStorage |
| RF-33 | Permitir reiniciar avance local. | Baja | Implementado |
| RF-34 | Consultar evidencias de progreso por diagnóstico. | Media | API; UI pendiente |
| RF-35 | Registrar evidencia textual de una tarea. | Media | API parcial; validar IDs |

### 1.4 Evolución

| ID | Requerimiento | Prioridad | Estado |
|---|---|---|---|
| RF-36 | Presentar historial de puntajes de seguridad y riesgo. | Alta | Implementado |
| RF-37 | Representar gráficamente evolución del riesgo. | Media | Implementado |
| RF-38 | Mostrar primer y último resultado, variación y punto débil. | Media | Implementado |

### 1.5 Formación y normativa

| ID | Requerimiento | Prioridad | Estado |
|---|---|---|---|
| RF-39 | Consultar catálogo público de cursos. | Media | API implementada |
| RF-40 | Consultar videos y documentos de cursos. | Media | Validar experiencia completa |
| RF-41 | Consultar información legal y normativa. | Media | Contenido frontend |
| RF-42 | Consultar documentos de privacidad y términos. | Alta | Contenido frontend |

### 1.6 Comunidad

| ID | Requerimiento | Prioridad | Estado |
|---|---|---|---|
| RF-43 | Consultar publicaciones públicas. | Media | Implementado |
| RF-44 | Filtrar por categoría y buscar por texto. | Media | Implementado |
| RF-45 | Consultar detalle y comentarios. | Media | Implementado |
| RF-46 | Crear publicaciones autenticadas. | Media | Implementado |
| RF-47 | Editar publicaciones propias visibles. | Media | Implementado |
| RF-48 | Eliminar lógicamente publicaciones propias. | Media | Implementado |
| RF-49 | Crear comentarios y respuestas a comentarios principales. | Media | Implementado |
| RF-50 | Editar o eliminar comentarios propios. | Media | Implementado |
| RF-51 | Reportar publicaciones o comentarios. | Media | Implementado |
| RF-52 | Impedir reportes duplicados del mismo usuario y contenido. | Media | Implementado |

### 1.7 Administración y auditoría

| ID | Requerimiento | Prioridad | Estado |
|---|---|---|---|
| RF-53 | Permitir autenticación administrativa. | Alta | Implementado |
| RF-54 | Restringir rutas administrativas al rol admin. | Alta | Backend |
| RF-55 | Consultar cursos desde administración. | Media | Implementado |
| RF-56 | Crear, editar y eliminar cursos. | Media | Implementado |
| RF-57 | Agregar y eliminar videos. | Media | Implementado |
| RF-58 | Cargar y eliminar documentos. | Media | Implementado |
| RF-59 | Consultar reportes de comunidad. | Media | Implementado |
| RF-60 | Ocultar, restaurar o descartar contenido reportado. | Media | Implementado |
| RF-61 | Consultar contenido oculto. | Media | Implementado |
| RF-62 | Registrar eventos relevantes. | Alta | Implementado |
| RF-63 | Consultar registros de auditoría. | Media | Implementado |

## 2. Requerimientos no funcionales

| ID | Categoría | Requerimiento |
|---|---|---|
| RNF-01 | Seguridad | Almacenar contraseñas mediante Bcrypt. |
| RNF-02 | Seguridad | Exigir JWT válido en rutas privadas. |
| RNF-03 | Seguridad | Validar rol admin en backend para rutas administrativas. |
| RNF-04 | Seguridad | Almacenar tokens de verificación y recuperación como hash y con expiración. |
| RNF-05 | Seguridad | Limitar solicitudes de autenticación y proteger contra intentos reiterados. |
| RNF-06 | Seguridad | Validar entradas de API antes de procesarlas. |
| RNF-07 | Privacidad | Registrar aceptación de políticas, términos y versión. |
| RNF-08 | Integridad | Gestionar persistencia mediante MySQL y Sequelize. |
| RNF-09 | Mantenibilidad | Separar vistas, rutas, controladores, modelos, middleware y utilidades. |
| RNF-10 | Compatibilidad | Soportar navegadores modernos compatibles con React. |
| RNF-11 | Usabilidad | Comunicar errores de validación y estados de operación. |
| RNF-12 | Configuración | Gestionar secretos mediante variables de entorno. |
| RNF-13 | Disponibilidad | Iniciar el servidor después de establecer conexión con la base de datos. |
| RNF-14 | Rendimiento | Limitar y paginar consultas de comunidad. |
| RNF-15 | Trazabilidad | Registrar fecha, acción y contexto disponible de eventos. |
| RNF-16 | Despliegue | Configurar CORS, API, correo y base de datos por ambiente. |