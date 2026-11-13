# Historial y evolución de diagnósticos

## 1. Propósito

El módulo de historial permite al usuario consultar diagnósticos anteriores. El módulo de evolución presenta los cambios en los puntajes de seguridad y riesgo a través del tiempo.

## 2. Consulta del historial

1. El usuario inicia sesión.
2. Accede al apartado de historial.
3. El frontend solicita los diagnósticos asociados a la sesión.
4. El backend consulta los registros del usuario autenticado.
5. El sistema presenta los resultados ordenados cronológicamente.
6. El usuario puede revisar las fechas y puntajes de evaluaciones anteriores.

Un usuario únicamente puede consultar sus propios diagnósticos.

## 3. Visualización de evolución

La información de evolución contempla:

- Historial de puntajes de seguridad.
- Historial de puntajes de riesgo.
- Representación gráfica de la evolución del riesgo.
- Primer resultado registrado.
- Último resultado registrado.
- Variación entre resultados.
- Punto débil identificado.

Cuando no existen datos suficientes, la interfaz informa que no hay información disponible para presentar.

## 4. Estadísticas públicas

La plataforma dispone de una operación para consultar estadísticas públicas agregadas. La inspección identificó que estas estadísticas se procesan en memoria después de consultar diagnósticos.

## 5. Endpoints relacionados

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| GET | `/api/diagnostics` | Autenticado | Consultar historial propio. |
| GET | `/api/public/stats` | Público | Consultar estadísticas agregadas. |

## 6. Entidad principal

La tabla `diagnostics` almacena información del diagnóstico, incluyendo:

- `id`
- `user_id`
- `company_name`
- `sector`
- `company_size`
- `answers`
- `security_score`
- `risk_score`
- `weakest_point`
- `created_at`