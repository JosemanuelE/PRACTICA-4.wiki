# Comunidad

## 1. Propósito

El módulo de comunidad permite consultar y compartir experiencias relacionadas con las categorías de contenido habilitadas en la plataforma.

## 2. Consulta de publicaciones

Los visitantes pueden consultar publicaciones visibles. La consulta permite:

- Listar publicaciones públicas.
- Filtrar por categoría.
- Buscar por texto.
- Consultar el detalle de una publicación.
- Consultar comentarios.
- Navegar por resultados paginados.

## 3. Creación y gestión de publicaciones

Los usuarios autenticados pueden crear publicaciones. El autor puede editar o eliminar sus propias publicaciones mientras sean visibles.

La eliminación de publicaciones propias es lógica.

**Procedimiento de publicación:**
1. El usuario inicia sesión.
2. Accede al módulo de comunidad.
3. Selecciona la opción para crear una publicación.
4. Ingresa la categoría, título y contenido.
5. El sistema valida la información.
6. El backend registra la publicación.
7. La publicación queda disponible según su estado.

## 4. Comentarios y respuestas

Los usuarios autenticados pueden comentar publicaciones visibles y responder a comentarios principales.

Las respuestas no permiten un anidamiento arbitrario: se limitan a responder a un comentario principal.

El autor de un comentario puede editarlo o eliminarlo.

## 5. Reportes de contenido

Los usuarios autenticados pueden reportar publicaciones o comentarios visibles.

Los motivos de reporte identificados son:
- Spam.
- Fuera de tema.
- Abuso.
- Datos sensibles.
- Otro.

El detalle del reporte es opcional. El sistema impide que un mismo usuario reporte duplicadamente el mismo contenido.

## 6. Categorías de comunidad

Las categorías identificadas incluyen:

- Phishing.
- Backups.
- Ransomware.
- Control de acceso.
- Protección de datos.
- Respuesta a incidentes.
- Hecho.

## 7. Endpoints de comunidad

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

## 8. Estados y moderación

Las publicaciones y comentarios tienen estados que permiten gestionar su visibilidad. El administrador puede ocultar contenido reportado, consultar contenido oculto y restaurarlo cuando corresponda.

El contenido eliminado no se restaura mediante la ruta de moderación.
