# Entregable 2: Servicio HTTP de evaluación

La API local ofrece operaciones para iniciar y administrar sesiones, evaluar contraseñas y consultar el resumen privado de una sesión. El notebook implementa el servidor y lo prueba mediante solicitudes HTTP reales, sin una interfaz gráfica.

## Características

- Crea, consulta, actualiza y elimina sesiones de evaluación.
- Evalúa contraseñas y devuelve los cinco criterios, la fortaleza, las advertencias y las sugerencias.
- Valida tipos y límites de los datos recibidos y comunica los errores mediante códigos HTTP y respuestas JSON.
- Protege el resumen de cada sesión con autenticación y autorización por propietario.
- Evita almacenar las contraseñas evaluadas y mantiene un contador por sesión.
- Incluye pruebas de contrato, seguridad, privacidad y propiedades HTTP.

## Rutas y respuestas

| Método | Ruta | Respuestas documentadas | Función |
| --- | --- | --- | --- |
| `GET` | `/` | `200` | Bienvenida, criterios y rutas disponibles. |
| `GET` | `/sesiones` | `200` | Lista las sesiones sin exponer contraseñas. |
| `POST` | `/sesiones` | `201`, `400` | Crea una sesión; al crearla devuelve `Location`. |
| `GET` | `/sesiones/{id}` | `200`, `404` | Consulta el estado de una sesión. |
| `PUT` | `/sesiones/{id}` | `200`, `400`, `404` | Actualiza la etiqueta o el estado activo. |
| `DELETE` | `/sesiones/{id}` | `204`, `404` | Elimina una sesión. |
| `POST` | `/sesiones/{id}/evaluar` | `200`, `400`, `404` | Evalúa una contraseña sin guardarla. |
| `POST` | `/sesiones/{id}/continuar` | `200`, `400`, `404` | Procesa la decisión de continuar o salir. |
| `GET` | `/sesiones/{id}/resumen` | `200`, `401`, `403`, `404` | Consulta el resumen de la sesión con control de acceso. |

Una ruta conocida con un método no permitido responde `405` e incluye `Allow`; una ruta desconocida responde `404`. Los errores de validación se devuelven como `400`.

## Validación y respuestas

- `contrasena` debe ser texto no vacío, sin espacios y de hasta 64 caracteres. Una petición inválida no aumenta el contador `evaluadas`.
- Se verifican longitud mínima de 8, mayúscula, minúscula, número y símbolo. Cada condición se informa como `cumple` o `no cumple`.
- La fortaleza es `fuerte` con cinco condiciones, `media` con tres o cuatro y `débil` con dos o menos. Las contraseñas comunes siempre son débiles y producen una advertencia; para contraseñas no fuertes se devuelve una sugerencia por cada condición incumplida.
- La etiqueta de sesión es obligatoria y admite de 1 a 50 caracteres. `activa` debe ser un booleano.
- Las respuestas JSON se verifican contra esquemas que siguen la estructura de OpenAPI 3.1.1.

## Sesiones, autenticación y privacidad

El resumen de una sesión requiere una ficha de autenticación. La API distingue entre falta de autenticación (`401`) y acceso a una sesión ajena (`403`). El notebook verifica que las contraseñas evaluadas no se almacenen ni aparezcan en las consultas de sesiones o resúmenes; también comprueba que el cliente no pueda imponer el `id` ni alterar `evaluadas`.

Las fichas y sesiones incluidas en el cuaderno son datos de prueba locales, no credenciales de cuentas reales.

## Pruebas y ejecución

[`pruebas/verificacion_api_http_validador_contrasenas_grupo06.ipynb`](pruebas/verificacion_api_http_validador_contrasenas_grupo06.ipynb) contiene 32 métodos de prueba distribuidos en seis suites `unittest`. Algunos métodos agrupan casos mediante `subTest`. La cobertura incluye consulta inicial, ciclos de sesión, validación y límites, clasificación, contrato JSON, autenticación y privacidad, propiedades de métodos HTTP y tiempo de respuesta.

Desde la raíz del repositorio, prepara Jupyter con `python -m pip install -r requirements.txt`. El servidor de la API usa la biblioteca estándar de Python; para el notebook se requiere Python 3.9 o posterior.

1. Abre el notebook en Jupyter.
2. Confirma que el entorno use Python 3.9 o posterior.
3. Ejecuta las celdas en orden. El servidor escucha en `127.0.0.1` usando un puerto libre y las pruebas le envían solicitudes mediante `urllib`.
4. La celda final apaga el servidor.

El servidor y el cliente de prueba usan la biblioteca estándar de Python (`http.server`, `urllib`, `json`, `threading` y `unittest`). No se requiere conectividad a servicios externos.
