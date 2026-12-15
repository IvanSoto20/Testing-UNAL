# Evaluador de contraseñas | Grupo 06

Proyecto de Testing de software de la Universidad Nacional de Colombia. El sistema evalúa contraseñas desde una aplicación de consola y ofrece el mismo flujo mediante una API HTTP local.

## Entregables

| Entregable | Descripción |
| --- | --- |
| [Consola](entregable_1_consola/README.md) | Aplicación interactiva, casos de prueba y resultados para las versiones 1.0 y 1.1. |
| [API HTTP](entregable_2_api/README.md) | Servicio local, contrato de rutas y pruebas automatizadas mediante peticiones HTTP. |

El [plan de pruebas](plan_de_pruebas.md) reúne el alcance, los criterios de aceptación, el conjunto de casos de consola, la estrategia para la API, los riesgos y el cronograma.

## Estructura

```text
plan_de_pruebas.md
requirements.txt
entregable_1_consola/
├── README.md
└── pruebas/
    └── planificacion_casos_validador_contrasenas_grupo06.ipynb
entregable_2_api/
├── README.md
└── pruebas/
    └── verificacion_api_http_validador_contrasenas_grupo06.ipynb
```

## Reglas principales

Una contraseña debe tener entre 1 y 64 caracteres y no contener espacios. La evaluación revisa cinco condiciones: longitud mínima de ocho caracteres, mayúscula, minúscula, número y símbolo. El resultado es **fuerte** con cinco condiciones cumplidas, **media** con tres o cuatro y **débil** con dos o menos. Las contraseñas incluidas en la lista de comunes siempre se clasifican como débiles.

## Ejecución

Instala el entorno desde la raíz del repositorio:

```bash
python -m pip install -r requirements.txt
```

Después abre el notebook del entregable que quieras revisar en Jupyter y ejecuta sus celdas en orden. La API requiere Python 3.9 o posterior y levanta un servidor local durante las pruebas. `matplotlib` es opcional y solo se usa para el gráfico del cronograma.
