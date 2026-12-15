# API del validador de contraseñas

La API HTTP local y las pruebas de este entregable están reunidas en un único notebook. Las peticiones de prueba se envían al servidor local; no se requiere una interfaz web ni una base de datos para el material incluido.

## Archivo y ejecución

- [`testing/Pruebas_API_Grupo06_Validador_de_Contrasenas.ipynb`](testing/Pruebas_API_Grupo06_Validador_de_Contrasenas.ipynb): contiene el servidor, sus rutas y las pruebas de contrato, validación, sesiones y seguridad.

Abre el notebook en Jupyter y ejecuta sus celdas en orden. El propio notebook comprueba que Python sea 3.9 o posterior e inicia el servidor local durante la ejecución; una celda al final lo apaga. No se incluyó un archivo de dependencias separado.

## Rutas descritas en el notebook

| Método | Ruta | Uso |
| --- | --- | --- |
| `GET` | `/` | Información de bienvenida y rutas disponibles |
| `GET` / `POST` | `/sesiones` | Consultar o crear sesiones |
| `GET` / `PUT` / `DELETE` | `/sesiones/{id}` | Consultar, actualizar o eliminar una sesión |
| `POST` | `/sesiones/{id}/evaluar` | Evaluar una contraseña dentro de la sesión |
| `POST` | `/sesiones/{id}/continuar` | Procesar la decisión de continuar o salir |
| `GET` | `/sesiones/{id}/resumen` | Consultar el resumen privado de una sesión |

El notebook incluye casos de respuestas HTTP, validación de entradas, estructura JSON, gestión de sesiones y control de acceso. Los datos de autenticación que aparecen allí son fichas de prueba locales.

El servidor y las pruebas están definidos dentro del notebook; no se incluyó código de API en módulos independientes.
