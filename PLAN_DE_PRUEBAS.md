# Plan de pruebas: Validador de contraseñas

**Grupo:** 06 | **Sistema:** aplicación de consola y API HTTP local | **Versión del plan:** 1.0 | **Requisitos:** RF-01 a RF-19

## 1. Propósito y sistema bajo prueba

Este plan define cómo comprobar que el Validador de contraseñas presenta sus reglas, rechaza entradas no permitidas, evalúa los cinco criterios de composición, clasifica la fortaleza y mantiene el flujo de sesión esperado.

El sistema tiene dos entregables:

1. **Consola:** interacción para ingresar una contraseña, consultar el resultado y decidir si se evalúa otra.
2. **API local:** operaciones HTTP para administrar sesiones y evaluar contraseñas. La API extiende el flujo de consola con recursos de sesión, respuestas JSON y control de acceso al resumen.

Los notebooks ejecutables están en [Entregable 1 — Consola](entregable_1_consola/pruebas/planificacion_casos_validador_contrasenas_grupo06.ipynb) y [Entregable 2 — API](entregable_2_api/pruebas/verificacion_api_http_validador_contrasenas_grupo06.ipynb).

## 2. Requisitos cubiertos

| ID | Resultado esperado |
| --- | --- |
| RF-01 | Mostrar bienvenida con los cinco criterios. |
| RF-02 | Solicitar la contraseña a evaluar. |
| RF-03 | Rechazar una contraseña vacía y permitir reintentar. |
| RF-04 | Rechazar contraseñas con espacios. |
| RF-05 | Rechazar contraseñas de más de 64 caracteres. |
| RF-06 | Verificar un mínimo de 8 caracteres. |
| RF-07 | Detectar al menos una mayúscula. |
| RF-08 | Detectar al menos una minúscula. |
| RF-09 | Detectar al menos un número. |
| RF-10 | Detectar al menos un símbolo que no sea letra, número ni espacio. |
| RF-11 | Informar cada criterio como `cumple` o `no cumple`. |
| RF-12 | Clasificar como fuerte si cumple los cinco criterios. |
| RF-13 | Clasificar como media si cumple tres o cuatro criterios. |
| RF-14 | Clasificar como débil si cumple dos criterios o menos. |
| RF-15 | Clasificar como débil una contraseña de la lista común, ignorando mayúsculas. |
| RF-16 | Mostrar una advertencia separada para una contraseña común. |
| RF-17 | Mostrar una sugerencia por cada criterio incumplido si no es fuerte. |
| RF-18 | Preguntar si se continúa o se sale; repetir ante una respuesta no reconocida. |
| RF-19 | Mostrar el total de contraseñas evaluadas y cerrar al salir. En la API incluye gestión de sesiones y sus resúmenes. |

## 3. Alcance

### Incluido

- Bienvenida, captura y validación de entradas.
- Fronteras de longitud: 1, 7, 8, 64 y 65 caracteres.
- Los cinco criterios, niveles de fortaleza, lista de contraseñas comunes y sugerencias.
- Flujo de continuar/salir y conteo de evaluaciones.
- Rutas HTTP, códigos de estado, cabeceras, estructura JSON y validación de datos.
- Ciclo de vida de sesiones, privacidad, autenticación y autorización.
- Propiedades de los métodos HTTP y tiempo de respuesta de referencia.

### Excluido

- Interfaz gráfica.
- Persistencia de contraseñas evaluadas o integración con cuentas reales.
- Pruebas de carga con miles de usuarios.
- Pruebas de seguridad de red.

## 4. Estrategia

| Técnica | Aplicación |
| --- | --- |
| Caja negra | Casos derivados de RF-01 a RF-19, particiones de equivalencia y análisis de límites. |
| Caja blanca | Revisión de condiciones de clasificación y ejecución de ramas de la lógica. |
| Caja gris | Comprobación del contador interno de evaluaciones para RF-19. |
| Manual | Revisión guiada de la interacción de consola. |
| Automatizada | Suite `unittest` reproducible sobre ambas versiones de la aplicación y peticiones HTTP a la API. |
| Exploratoria | Sesión acotada para buscar errores fuera de los casos diseñados. |
| Regresión | Reejecución del conjunto después de corregir los defectos de la versión 1.0. |

### Criterios de aceptación

- Los 19 requisitos deben tener al menos un caso aprobado.
- La versión candidata debe aprobar al menos el 95 % de los casos de consola.
- Los riesgos altos deben quedar cubiertos por pruebas de prioridad alta.
- Una entrada inválida no debe generar una excepción sin manejar ni incrementar el contador.
- Las contraseñas comunes deben clasificarse como débiles independientemente de sus mayúsculas.
- Las operaciones de API deben devolver los códigos, cabeceras y estructuras JSON documentados.
- El umbral de respuesta usado en el notebook de API es menor de 1 segundo por petición.

## 5. Entorno y datos

### Consola

- Python 3, Jupyter Notebook o Google Colab.
- `unittest` para automatización y `pandas` para presentar tablas; `matplotlib` es opcional para el gráfico del cronograma.
- Las pruebas ejercitan las versiones 1.0 y 1.1 dentro del notebook.

### API

- Python 3.9 o posterior y Jupyter Notebook.
- Servidor HTTP local en `127.0.0.1`, con puerto libre seleccionado al iniciar.
- `urllib` envía las peticiones; `unittest` organiza las suites. El servidor usa la biblioteca estándar de Python y se cierra al final del notebook.

### Datos

El plan de consola fija la semilla aleatoria en `2026` para hacer reproducibles los datos y el cronograma. Clasifica los datos en cuatro grupos: normales (5), límite (4), negativos (4) y error (2). Los casos también incluyen valores manuales para reglas y situaciones particulares.

Para la API se prueban, entre otros, valores vacíos, espacios, tipos incorrectos, campos ausentes, JSON mal formado y longitudes de 1, 7, 8, 64 y 65 caracteres. Para etiquetas de sesión se comprueban los límites de 1, 50 y 51 caracteres.

## 6. Casos de consola y resultados registrados

| ID | Caso y resultado esperado | v1.0 | v1.1 |
| --- | --- | --- | --- |
| CP-01 | La bienvenida explica los cinco criterios. | Pasó | Pasó |
| CP-02 | Se solicita la contraseña. | Pasó | Pasó |
| CP-03 | Se rechaza una contraseña vacía y se permite reintentar. | Pasó | Pasó |
| CP-04 | Se rechaza una contraseña con un espacio. | Falló | Pasó |
| CP-05 | Se rechaza una contraseña con varios espacios. | Falló | Pasó |
| CP-06 | Se acepta una contraseña de un carácter. | Pasó | Pasó |
| CP-07 | Se acepta una contraseña de 64 caracteres. | Pasó | Pasó |
| CP-08 | Se rechaza una contraseña de 65 caracteres. | Pasó | Pasó |
| CP-09 | Siete caracteres no cumplen la longitud mínima. | Pasó | Pasó |
| CP-10 | Ocho caracteres cumplen la longitud mínima. | Falló | Pasó |
| CP-11 | Se verifica la presencia y ausencia de mayúscula. | Pasó | Pasó |
| CP-12 | Se verifica la presencia y ausencia de minúscula. | Pasó | Pasó |
| CP-13 | Se verifica la presencia y ausencia de número. | Pasó | Pasó |
| CP-14 | Se verifica símbolo, letra, número y espacio. | Pasó | Pasó |
| CP-15 | Se informa cada criterio como `cumple` o `no cumple`. | Pasó | Pasó |
| CP-16 | Cinco criterios producen fortaleza `fuerte`. | Pasó | Pasó |
| CP-17 | Tres o cuatro criterios producen fortaleza `media`. | Pasó | Pasó |
| CP-18 | Dos criterios o menos producen fortaleza `débil`. | Pasó | Pasó |
| CP-19 | Una contraseña común en minúsculas se clasifica como débil. | Pasó | Pasó |
| CP-20 | Una contraseña común que cumple cinco criterios se clasifica como débil. | Falló | Pasó |
| CP-21 | Una contraseña común en mayúsculas se clasifica como débil. | Falló | Pasó |
| CP-22 | Se muestra una advertencia para contraseñas comunes. | Falló | Pasó |
| CP-23 | Se genera una sugerencia por cada criterio incumplido. | Pasó | Pasó |
| CP-24 | Una respuesta inválida al continuar vuelve a solicitarse. | Pasó | Pasó |
| CP-25 | Al salir se muestra el total de evaluaciones y se cierra la sesión. | Pasó | Pasó |
| CP-26 | Una entrada inválida no incrementa el total de evaluaciones. | Falló | Pasó |

Los resultados registrados son **19/26** casos aprobados en v1.0 y **26/26** en v1.1. La versión 1.0 presenta cuatro defectos registrados, corregidos antes de la regresión.

## 7. Plan de pruebas de API

El notebook de API implementa seis suites `unittest` con 32 métodos de prueba. Algunos métodos cubren varios datos con `subTest`.

| Área | Comprobaciones principales |
| --- | --- |
| Inicio y consulta | Bienvenida, listado de sesiones y consulta de sesiones existentes e inexistentes. |
| Validación y criterios | Entradas inválidas, espacios, tipos, JSON mal formado, límites de longitud, cinco criterios, clasificación y sugerencias. |
| Ciclo de sesión | Creación con etiqueta de 1 a 50 caracteres, actualización, evaluación, continuar/salir y eliminación. |
| Contrato | Estructura y tipos JSON de listados, sesiones, evaluaciones, resúmenes y errores; respuestas compatibles con los esquemas documentados. |
| Seguridad y privacidad | `401` si falta o es inválida la ficha, `403` para una sesión ajena, protección de propiedades y ausencia de contraseñas almacenadas. |
| Propiedades HTTP | `GET` seguro, idempotencia de `PUT`/`DELETE`, `POST` no idempotente, `404`, `405` con `Allow` y respuesta dentro del umbral de 1 segundo. |

### Rutas y códigos previstos

| Método | Ruta | Respuestas |
| --- | --- | --- |
| `GET` | `/` | `200` |
| `GET` | `/sesiones` | `200` |
| `POST` | `/sesiones` | `201` con `Location`, `400` |
| `GET` | `/sesiones/{id}` | `200`, `404` |
| `PUT` | `/sesiones/{id}` | `200`, `400`, `404` |
| `DELETE` | `/sesiones/{id}` | `204`, `404` |
| `POST` | `/sesiones/{id}/evaluar` | `200`, `400`, `404` |
| `POST` | `/sesiones/{id}/continuar` | `200`, `400`, `404` |
| `GET` | `/sesiones/{id}/resumen` | `200`, `401`, `403`, `404` |

Los cuerpos de error son JSON con el campo `error`. En las evaluaciones, un rechazo de entrada responde `400` y no incrementa `evaluadas`. El resumen es privado y requiere autenticación.

## 8. Riesgos y defectos

| ID | Riesgo | RPN | Nivel | Casos relacionados |
| --- | --- | ---: | --- | --- |
| R-01 | La lista común distingue entre mayúsculas y minúsculas. | 324 | Alto | CP-19 a CP-22 |
| R-02 | Error en el límite mínimo de 8 caracteres. | 240 | Alto | CP-09, CP-10 |
| R-03 | Se acepta una contraseña con espacios. | 210 | Alto | CP-04, CP-05 |
| R-04 | Una entrada inválida incrementa el contador. | 180 | Medio | CP-26 |
| R-05 | Se acepta una contraseña de más de 64 caracteres. | 120 | Medio | CP-08 |
| R-06 | Detección incorrecta de símbolos. | 84 | Bajo | CP-14 |
| R-07 | Se acepta una contraseña vacía. | 36 | Bajo | CP-03 |
| R-08 | Una opción inválida cierra la sesión sin confirmar. | 24 | Bajo | CP-24 |

| Defecto | Resumen | Severidad | Estado registrado |
| --- | --- | --- | --- |
| DEF-01 | La lista de contraseñas comunes distingue mayúsculas y minúsculas. | Alta | Cerrado |
| DEF-02 | Se aceptan contraseñas con espacios. | Alta | Cerrado |
| DEF-03 | Una contraseña de 8 caracteres no cumple la longitud mínima. | Alta | Cerrado |
| DEF-04 | Una entrada inválida incrementa las contraseñas evaluadas. | Media | Cerrado |

## 9. Cronograma y comunicación

Fechas planificadas y estimaciones consignadas en el notebook:

| Actividad | Responsable | Inicio | Fin |
| --- | --- | --- | --- |
| Planificación y análisis de riesgos | Analista | 2026-11-30 | 2026-11-30 |
| Diseño de casos | Analista | 2026-12-01 | 2026-12-02 |
| Preparación de datos | Analista | 2026-12-03 | 2026-12-03 |
| Automatización | Analista | 2026-12-03 | 2026-12-04 |
| Ejecución de v1.0 | Analista | 2026-12-07 | 2026-12-07 |
| Corrección de defectos | Desarrollador | 2026-12-08 | 2026-12-08 |
| Regresión | Analista | 2026-12-09 | 2026-12-09 |
| Informe y cierre | Líder | 2026-12-10 | 2026-12-10 |

El esfuerzo estimado es de 62 horas y el presupuesto estimado es de 3.100.000 COP. Los resultados se comunican al Grupo 06 en el informe de ejecución, registrando casos aprobados o fallidos y el estado de los defectos.

## 10. Criterio de cierre

La conclusión registrada para la aplicación de consola recomienda liberar la versión 1.1: aprobó los 26 casos y los cuatro defectos encontrados en v1.0 figuran como cerrados. Para la API, la suite documenta los comportamientos esperados de rutas, validación, contrato, sesiones, privacidad y propiedades HTTP; se revisan sus resultados ejecutando el notebook correspondiente.
