# Arquitectura del sistema

## 1. Estilo arquitectónico

Pymes Seguras utiliza una arquitectura cliente-servidor con separación entre frontend y backend. El frontend consume una API HTTP implementada con Express. El backend utiliza Sequelize como ORM para interactuar con una base de datos MySQL.

## 2. Tecnologías identificadas

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Frontend | React 19 y TypeScript | Vistas, formularios, navegación y resultados. |
| Enrutamiento | React Router 7 | Navegación entre páginas. |
| Formularios | React Hook Form | Gestión de formularios. |
| Estilos y compilación | Tailwind CSS 3, CSS y Vite 8 | Presentación y compilación. |
| Backend | Node.js, Express 5 y TypeScript | API y lógica de negocio. |
| Validación | express-validator y validaciones propias | Validación de solicitudes. |
| Autenticación | JWT y Bcrypt | Sesiones y protección de credenciales. |
| ORM y base de datos | Sequelize 6, MySQL y mysql2 | Modelado y persistencia. |
| Correo | Nodemailer | Verificación y recuperación de cuentas. |
| Archivos | Multer | Carga de documentos. |

## 3. Flujo lógico de componentes

```text
Usuario / Administrador
          |
          v
Frontend React + TypeScript
          |
          v
       API HTTP
          |
          v
Backend Node.js + Express
          |
          v
Middleware de autenticación,
autorización y validación
          |
          v
Controladores / Handlers
          |
          v
Sequelize
          |
          v
       MySQL
```

Los controladores también interactúan con Nodemailer/SMTP para el envío de correos y con el mecanismo de almacenamiento de archivos para gestionar documentos.

## 4. Organización del código

### Backend

| Directorio o archivo | Responsabilidad |
|---|---|
| `src/config` | Conexión y configuración. |
| `src/handlers` | Controladores y lógica de solicitudes. |
| `src/middleware` | Autenticación, autorización, validación y carga. |
| `src/models` | Entidades Sequelize. |
| `src/Utils` | Correo, tokens, auditoría, bloqueo y utilidades. |
| `src/router.ts` | Definición de rutas. |
| `server.ts` | Configuración del servidor Express. |
| `index.ts` | Inicio de la aplicación. |

### Frontend

| Directorio | Responsabilidad |
|---|---|
| `src/components` | Componentes de interfaz. |
| `layout` | Estructura visual compartida. |
| `src/config` | Configuración de API y sesión. |
| `src/utils` | Utilidades generales. |
| `src/content` | Contenido legal, preguntas, recomendaciones y guías. |
| `src/data` | Datos utilizados por la interfaz. |
| `src/view` | Vistas de usuario y administración. |

## 5. Comunicación entre componentes

1. El usuario interactúa con una vista del frontend.
2. El frontend valida y prepara los datos de la solicitud.
3. La solicitud se envía a un endpoint de la API.
4. Los middleware verifican autenticación, permisos y datos cuando corresponde.
5. El controlador ejecuta la operación solicitada.
6. Sequelize realiza las operaciones sobre MySQL.
7. El backend devuelve una respuesta HTTP.
8. El frontend presenta el resultado al usuario.
