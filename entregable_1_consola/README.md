# Entregable 1: Validador por consola

La aplicación de consola recibe una contraseña, verifica sus reglas de composición y comunica su nivel de fortaleza. El notebook incluye la implementación, el diseño de pruebas y la comparación entre las versiones 1.0 y 1.1.

## Características

- Flujo interactivo de bienvenida, ingreso de contraseña, resultado y decisión de continuar o salir.
- Validación de longitud y espacios antes de evaluar.
- Evaluación independiente de cinco criterios y presentación de su cumplimiento.
- Clasificación de fortaleza, detección de contraseñas comunes, advertencias y sugerencias.
- Conteo de contraseñas válidas evaluadas durante la sesión.
- Suite de regresión de 26 casos aplicada a las versiones 1.0 y 1.1.

## Reglas de evaluación

- Longitud permitida: de 1 a 64 caracteres; no se aceptan espacios.
- Se evalúan cinco condiciones: al menos 8 caracteres, una letra mayúscula, una minúscula, un número y un símbolo que no sea letra, número ni espacio.
- Cada condición se informa como `cumple` o `no cumple`.
- La clasificación es `fuerte` con 5 condiciones, `media` con 3 o 4 y `débil` con 2 o menos.
- Una contraseña de la lista de comunes siempre es `débil`, sin distinguir mayúsculas de minúsculas, y recibe una advertencia.
- Si no es fuerte, se presenta una sugerencia por cada condición incumplida.
- La sesión permite volver a evaluar o salir; al salir muestra cuántas contraseñas se evaluaron. Las entradas inválidas no incrementan ese total.

## Cuaderno y resultados

[`pruebas/planificacion_casos_validador_contrasenas_grupo06.ipynb`](pruebas/planificacion_casos_validador_contrasenas_grupo06.ipynb) contiene la aplicación y 26 casos automatizados con `unittest`. La versión 1.0 incluye defectos sembrados para el ejercicio de detección; el cuaderno registra 19 de 26 casos aprobados y cuatro defectos. En la versión 1.1 se registran 26 de 26 casos aprobados.

El [plan de pruebas del proyecto](../plan_de_pruebas.md) detalla los casos, los criterios de salida y el análisis de riesgos.

## Cómo ejecutar

Desde la raíz del repositorio, instala las dependencias con `python -m pip install -r requirements.txt`. Luego:

1. Abre el notebook en Jupyter o Google Colab.
2. Ejecuta las celdas en orden. Para probar el flujo interactivo, utiliza la celda de demostración indicada dentro del cuaderno.
3. La suite automatizada ejecuta los mismos casos sobre las versiones 1.0 y 1.1.

Las pruebas usan `unittest`. `matplotlib` solo se necesita para generar el gráfico del cronograma.
