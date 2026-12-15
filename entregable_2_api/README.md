# Entregable 2: Servicio HTTP de evaluación

El notebook contiene el servicio local del evaluador de contraseñas y las comprobaciones que se hacen mediante solicitudes HTTP. El material disponible no depende de una interfaz web ni de una base de datos.

## Cuaderno y puesta en marcha

- [`pruebas/verificacion_api_http_validador_contrasenas_grupo06.ipynb`](pruebas/verificacion_api_http_validador_contrasenas_grupo06.ipynb): implementa el servidor y reúne las verificaciones de contrato, entradas, sesiones y acceso.

Abre el cuaderno en Jupyter y ejecuta las celdas en secuencia. Comprueba que Python sea 3.9 o posterior, inicia un servidor local y lo detiene al final. No se recibió un archivo separado para instalar dependencias.

## Operaciones HTTP incluidas

| Método | Ruta | Uso |
| --- | --- | --- |
| `GET` | `/` | Consultar la bienvenida y las rutas |
| `GET` / `POST` | `/sesiones` | Consultar o crear sesiones |
| `GET` / `PUT` / `DELETE` | `/sesiones/{id}` | Leer, actualizar o borrar una sesión |
| `POST` | `/sesiones/{id}/evaluar` | Comprobar una contraseña |
| `POST` | `/sesiones/{id}/continuar` | Registrar si se continúa o se termina |
| `GET` | `/sesiones/{id}/resumen` | Obtener el resumen privado |

Las verificaciones cubren códigos HTTP, validación de entradas, formato JSON, operaciones de sesión y control de acceso. Las credenciales incluidas son fichas ficticias para las pruebas locales.

El servidor y sus comprobaciones se encuentran en el cuaderno; no se recibió una implementación de API en archivos independientes.
