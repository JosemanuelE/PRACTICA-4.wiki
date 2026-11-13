# Seguridad y reglas de negocio

## 1. Controles de seguridad identificados

- Las contraseñas se almacenan mediante Bcrypt.
- Las rutas privadas requieren un JWT válido.
- El middleware administrativo valida el rol `admin`.
- Los tokens de verificación y recuperación se almacenan como hash, tienen expiración y control de uso.
- Existe limitación de solicitudes de autenticación.
- Se registran fallos y se aplican bloqueos temporales.
- Las entradas de API se validan mediante express-validator y validaciones propias.
- Se aplica autorización por propiedad para diagnósticos, publicaciones y comentarios.
- Se registran eventos relevantes mediante auditoría.
- La carga de archivos se gestiona mediante Multer.

## 2. Reglas de negocio

| ID | Regla |
|---|---|
| RN-01 | El correo electrónico identifica de forma única una cuenta. |
| RN-02 | El registro requiere aceptar tratamiento de datos y términos. |
| RN-03 | La contraseña tiene mínimo ocho caracteres en registro y restablecimiento. |
| RN-04 | Una cuenta no puede iniciar sesión mientras no verifique su correo. |
| RN-05 | El JWT de usuario tiene vigencia de siete días. |
| RN-06 | El token de verificación tiene vigencia de 24 horas. |
| RN-07 | El token de recuperación tiene vigencia de una hora. |
| RN-08 | Se registran fallos y se bloquea temporalmente después de cinco intentos fallidos, según la utilidad de bloqueo. |
| RN-09 | El limitador general de autenticación permite hasta 40 solicitudes por IP en diez minutos. |
| RN-10 | El cuestionario tiene once preguntas cuyos pesos suman 100. |
| RN-11 | Las respuestas admitidas son Sí, Parcial y No. |
| RN-12 | Sí equivale al 100 % del peso; Parcial al 50 %; No a cero. |
| RN-13 | Riesgo = 100 − puntaje de seguridad. |
| RN-14 | Niveles: 80–100 bajo; 55–79 moderado; 30–54 alto; 0–29 crítico. |
| RN-15 | El punto débil prioriza respuestas No; si no existen, considera Parcial. |
| RN-16 | Sectores: comercio, servicios, manufactura, alimentos, tecnología, construcción, transporte, salud, educación y otro. |
| RN-17 | Tamaños: micro, pequeña y mediana. |
| RN-18 | El plan genera una tarea para Sí, dos para Parcial y tres para No. |
| RN-19 | La evidencia debe tener entre 20 y 400 caracteres y no contener confirmaciones triviales ni secuencias numéricas largas. |
| RN-20 | Un usuario solo consulta diagnósticos propios. |
| RN-21 | Un usuario solo edita o elimina sus publicaciones y comentarios visibles. |
| RN-22 | Los comentarios permiten responder a un comentario principal, no anidamiento arbitrario. |
| RN-23 | Categorías de comunidad: phishing, backups, ransomware, control de acceso, protección de datos, respuesta a incidentes y hecho. |
| RN-24 | Motivos de reporte: spam, fuera de tema, abuso, datos sensibles y otro. |
| RN-25 | El administrador oculta o restaura contenido; el eliminado no se restaura por la ruta de moderación. |
| RN-26 | Si la tabla de cursos está vacía, el backend crea tres cursos iniciales. |

## 3. Hallazgos técnicos de seguridad e integridad

| ID | Hallazgo | Efecto identificado |
|---|---|---|
| SEG-01 | Archivo `.env` incluido en el paquete. | Exposición de secretos. |
| SEG-02 | Secreto JWT alternativo de desarrollo en código. | Riesgo de utilizar un secreto conocido. |
| SEG-03 | El frontend envía puntajes calculados en cliente. | Posibilidad de manipulación del resultado. |
| SEG-04 | `connectDB()` no se espera antes de `listen()`. | El servidor podría atender solicitudes sin base de datos lista. |
| SEG-05 | CORS limitado a orígenes locales. | El frontend desplegado podría quedar bloqueado. |
| SEG-06 | Estadísticas agregadas en memoria tras consultar diagnósticos. | Costo creciente. |
| SEG-07 | Checklist guardado en `localStorage`. | El avance no se sincroniza entre dispositivos. |
| SEG-08 | Backend acepta IDs de tarea terminados en `-1` solamente. | Rechazo de tareas `-2` y `-3` generadas por frontend. |
| SEG-09 | Backend valida rango, pero no correspondencia entre respuesta y puntaje. | Integridad débil del diagnóstico. |
| SEG-10 | No se identifican scripts de pruebas automatizadas. | Regresiones difíciles de detectar. |

## 4. Observaciones de alcance

La documentación describe controles identificados en el código fuente. Su presencia no equivale a una certificación de seguridad ni confirma su comportamiento en producción.
