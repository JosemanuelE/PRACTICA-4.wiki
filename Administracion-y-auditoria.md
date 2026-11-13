# Administración y auditoría

## 1. Propósito

El módulo administrativo permite gestionar recursos de formación, revisar reportes de la comunidad, moderar contenido y consultar eventos registrados por el sistema.

## 2. Acceso administrativo

Las rutas administrativas están restringidas al rol `admin` mediante middleware de autorización en el backend.

El sistema dispone de un mecanismo de autenticación administrativa.


## 3. Moderación de comunidad

**Procedimiento de moderación:**
1. El administrador accede al apartado de reportes.
2. El sistema consulta los reportes recibidos.
3. El administrador revisa el contenido reportado y el motivo.
4. Puede ocultar el contenido, restaurarlo cuando corresponda o descartar el reporte.
5. Puede consultar el listado de contenido oculto.
6. El sistema actualiza el estado correspondiente.

El contenido eliminado no se restaura mediante la ruta de moderación.

## 4. Auditoría

El sistema registra eventos relevantes para permitir su consulta administrativa.

La información de auditoría puede incluir:

- Usuario.
- Correo.
- Acción.
- Dirección IP.
- Agente de usuario.
- Detalles del evento.
- Fecha de creación.

Los campos de contexto se presentan cuando están disponibles.

## 5. Endpoints administrativos

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| POST | `/admin/auth/login` | Público | Autenticación administrativa. |
| GET | `/admin/audit-logs` | Admin | Consultar auditoría. |
| GET | `/admin/community/reports` | Admin | Listar reportes. |
| GET | `/admin/community/hidden` | Admin | Listar contenido oculto. |
| PATCH | `/admin/community/reports/:id` | Admin | Gestionar reporte. |
| PATCH | `/admin/community/:type/:id` | Admin | Cambiar estado de contenido. |
