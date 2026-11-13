# Registro y autenticación

## 1. Registro de cuenta

El sistema permite crear una cuenta mediante nombre, correo electrónico y contraseña.

**Procedimiento:**
1. El visitante accede al formulario de registro.
2. Ingresa nombre, correo y contraseña.
3. El sistema valida el formato del correo.
4. El sistema verifica que la contraseña tenga mínimo ocho caracteres.
5. El usuario acepta el tratamiento de datos y los términos.
6. El backend comprueba que el correo no esté registrado.
7. Se crea la cuenta con estado pendiente de verificación.
8. Se genera un token de verificación.
9. Se envía un enlace al correo registrado.

**Reglas:**
- El correo electrónico identifica de forma única una cuenta.
- La aceptación de políticas y términos es obligatoria.
- Las contraseñas se almacenan mediante hash Bcrypt.
- La contraseña debe tener mínimo ocho caracteres.

## 2. Verificación de correo

1. El usuario abre el enlace recibido.
2. El frontend envía el token al endpoint de verificación.
3. El backend comprueba que el token exista, sea válido y esté vigente.
4. Si la validación es correcta, la cuenta queda verificada.
5. El token se considera utilizado y no puede reutilizarse.

El token de verificación tiene una vigencia de 24 horas. Existe una funcionalidad para reenviar el correo de verificación.

## 3. Inicio de sesión

1. El usuario ingresa correo y contraseña.
2. El backend localiza la cuenta.
3. Se compara la contraseña ingresada con el hash almacenado.
4. Se comprueba que el correo esté verificado.
5. Si las credenciales son válidas, se emite un JWT.
6. El frontend utiliza el token para acceder a rutas privadas.

El JWT de usuario tiene una vigencia de siete días.

## 4. Recuperación de contraseña

1. El usuario solicita recuperar su contraseña mediante su correo.
2. El sistema procesa la solicitud sin revelar si el correo existe.
3. Se genera un token de recuperación.
4. Se envía un enlace al correo correspondiente.
5. El usuario abre el enlace y establece una nueva contraseña.
6. El backend valida el token y su vigencia.
7. Se valida que la contraseña tenga mínimo ocho caracteres.
8. Se actualiza la contraseña mediante hash.
9. El token se marca como utilizado.

El token de recuperación tiene una vigencia de una hora y es de un solo uso.

## 5. Control de intentos

- Se registran los intentos fallidos de autenticación.
- Después de cinco intentos fallidos se aplica un bloqueo temporal, según la utilidad de bloqueo.
- El limitador general permite hasta 40 solicitudes por IP en diez minutos.

## 6. Endpoints relacionados

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| POST | `/auth/register` | Público | Crear cuenta. |
| POST | `/auth/login` | Público | Iniciar sesión. |
| GET | `/auth/me` | Autenticado | Consultar sesión. |
| POST | `/auth/verify-email` | Público | Verificar correo. |
| POST | `/auth/resend-verification` | Público | Reenviar verificación. |
| POST | `/auth/forgot-password` | Público | Solicitar recuperación. |
| POST | `/auth/reset-password` | Público | Restablecer contraseña. |
| POST | `/admin/auth/login` | Público | Autenticación administrativa. |
