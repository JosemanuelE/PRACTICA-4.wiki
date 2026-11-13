# Descripción general

## 1. Propósito

Pymes Seguras es una aplicación web orientada a apoyar a pequeñas y medianas empresas en la identificación y mejora de sus prácticas básicas de ciberseguridad. Su propósito es facilitar un diagnóstico guiado y convertir sus resultados en recomendaciones y acciones de mejora.

## 2. Objetivo general

Facilitar a las PYMES una herramienta digital de orientación que permita reconocer brechas básicas de ciberseguridad y organizar acciones de mejora mediante diagnósticos, recomendaciones y recursos de formación.

## 3. Objetivos específicos

- Permitir el registro, verificación y autenticación de usuarios.
- Recopilar información sobre las prácticas de seguridad empresarial.
- Calcular indicadores de seguridad y riesgo.
- Identificar prácticas débiles y presentar recomendaciones.
- Conservar diagnósticos para consultar su evolución.
- Publicar material educativo e información normativa.
- Facilitar el intercambio de experiencias mediante una comunidad.
- Permitir la administración de cursos, la moderación de contenido y la consulta de auditoría.

## 4. Alcance funcional

La plataforma contempla los siguientes módulos:

1. Cuentas y autenticación.
2. Cuestionario de autoevaluación.
3. Evaluación de seguridad y riesgo.
4. Recomendaciones y plan de acción.
5. Historial y evolución de resultados.
6. Formación y normativa.
7. Comunidad de usuarios.
8. Administración de cursos y recursos.
9. Moderación de comunidad.
10. Auditoría de eventos.

## 5. Actores del sistema

| Actor | Responsabilidades |
|---|---|
| Visitante | Acceder al contenido público, registrarse e iniciar sesión. |
| Usuario registrado | Realizar diagnósticos, consultar historial y recomendaciones, y participar en la comunidad. |
| Administrador | Gestionar cursos y recursos, moderar contenido y consultar auditoría. |
| Servicio SMTP | Enviar correos de verificación y recuperación de contraseña. |
| MySQL | Persistir usuarios, diagnósticos, contenidos y registros. |

## 6. Límites del sistema

Pymes Seguras funciona como una plataforma de orientación y autoevaluación. El alcance identificado no incluye:

- Escaneo de redes.
- Ejecución de pruebas de penetración.
- Detección automática de vulnerabilidades.
- Integración con inteligencia artificial o aprendizaje automático.
- Certificación de cumplimiento normativo.

Las recomendaciones se basan en reglas y contenido definido en el frontend.
