# Modelo de datos y API REST

## 1. Modelo de datos

| Tabla | Atributos principales | Propósito |
|---|---|---|
| `users` | `id`, `name`, `email`, `password`, `role`, `email_verified`, `privacy_accepted_at`, `terms_accepted_at`, `policies_version` | Usuarios, credenciales, rol y aceptación de políticas. |
| `diagnostics` | `id`, `user_id`, `company_name`, `sector`, `company_size`, `answers`, `security_score`, `risk_score`, `weakest_point`, `created_at` | Evaluaciones. |
| `plan_progress` | `id`, `user_id`, `diagnostic_id`, `task_id`, `proof`, `created_at` | Evidencias de cumplimiento. |
| `courses` | `id`, `title`, `description`, `sort_order` | Catálogo de cursos. |
| `course_videos` | `id`, `course_id`, `url`, `title`, `sort_order` | Videos asociados a cursos. |
| `course_files` | `id`, `course_id`, `name`, `url`, `sort_order` | Documentos asociados a cursos. |
| `auth_tokens` | `id`, `user_id`, `type`, `token_hash`, `expires_at`, `used_at` | Tokens de cuenta. |
| `login_guards` | `identifier`, `fail_count`, `locked_until` | Control de intentos de autenticación. |
| `audit_logs` | `id`, `user_id`, `email`, `action`, `ip`, `user_agent`, `details`, `created_at` | Auditoría. |
| `community_topics` | `id`, `user_id`, `category`, `title`, `content`, `status`, `created_at`, `updated_at` | Publicaciones. |
| `community_comments` | `id`, `topic_id`, `user_id`, `parent_comment_id`, `content`, `status`, `created_at`, `updated_at` | Comentarios y respuestas. |
| `community_reports` | `id`, `reporter_id`, `target_type`, `target_id`, `reason`, `details`, `status`, `created_at` | Reportes de contenido. |

## 2. Relaciones principales

- `users` 1:N `diagnostics`.
- `users` 1:N `plan_progress`.
- `users` 1:N `auth_tokens`.
- `users` 1:N `audit_logs`.
- `users` 1:N `community_topics`.
- `users` 1:N `community_comments`.
- `users` 1:N `community_reports`.
- `diagnostics` 1:N `plan_progress`.
- `courses` 1:N `course_videos`.
- `courses` 1:N `course_files`.
- `community_topics` 1:N `community_comments`.
- `community_comments` tiene una relación recursiva mediante `parent_comment_id`.

`community_reports` utiliza `target_type` y `target_id` para identificar el contenido reportado.

El progreso del checklist del frontend se guarda en `localStorage` y no debe confundirse con la tabla `plan_progress`.

## 3. API de autenticación

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| POST | `/auth/register` | Público | Crear cuenta. |
| POST | `/auth/login` | Público | Iniciar sesión. |
| GET | `/auth/me` | Autenticado | Consultar sesión. |
| POST | `/auth/verify-email` | Público | Verificar correo. |
| POST | `/auth/resend-verification` | Público | Reenviar verificación. |
| POST | `/auth/forgot-password` | Público | Solicitar recuperación. |
| POST | `/auth/reset-password` | Público | Restablecer contraseña. |

## 4. API de diagnósticos

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| GET | `/api/public/stats` | Público | Estadísticas agregadas. |
| POST | `/api/diagnostics` | Autenticado | Guardar diagnóstico. |
| GET | `/api/diagnostics` | Autenticado | Consultar historial propio. |
| GET | `/api/diagnostics/:id/progress` | Autenticado | Consultar evidencias. |
| POST | `/api/diagnostics/:id/progress` | Autenticado | Registrar evidencia. |

## 5. API de cursos

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| GET | `/api/courses` | Público | Consultar cursos y recursos. |
| GET | `/api/courses/private` | Autenticado | Consultar cursos en ruta protegida. |

## 6. API de comunidad

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| GET | `/api/community/topics` | Público | Listar temas con filtros y paginación. |
| GET | `/api/community/topics/:id` | Público | Consultar detalle. |
| POST | `/api/community/topics` | Autenticado | Crear tema. |
| PATCH | `/api/community/topics/:id` | Autenticado | Editar tema propio. |
| DELETE | `/api/community/topics/:id` | Autenticado | Eliminar tema propio. |
| POST | `/api/community/topics/:id/comments` | Autenticado | Crear comentario o respuesta. |
| PATCH | `/api/community/comments/:id` | Autenticado | Editar comentario propio. |
| DELETE | `/api/community/comments/:id` | Autenticado | Eliminar comentario propio. |
| POST | `/api/community/reports` | Autenticado | Reportar contenido. |

## 7. API administrativa

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| POST | `/admin/auth/login` | Público | Autenticación administrativa. |
| GET | `/admin/audit-logs` | Admin | Consultar auditoría. |
| GET | `/admin/community/reports` | Admin | Listar reportes. |
| GET | `/admin/community/hidden` | Admin | Listar contenido oculto. |
| PATCH | `/admin/community/reports/:id` | Admin | Gestionar reporte. |
| PATCH | `/admin/community/:type/:id` | Admin | Cambiar estado de contenido. |
| GET | `/admin/courses` | Admin | Listar cursos. |
| POST | `/admin/courses` | Admin | Crear curso. |
| PUT | `/admin/courses/:id` | Admin | Actualizar curso. |
| DELETE | `/admin/courses/:id` | Admin | Eliminar curso. |
| POST | `/admin/courses/:id/videos` | Admin | Añadir video. |
| DELETE | `/admin/courses/:id/videos/:videoId` | Admin | Eliminar video. |
| POST | `/admin/courses/:id/files` | Admin | Cargar documento. |
| DELETE | `/admin/courses/:id/files/:fileId` | Admin | Eliminar documento. |
