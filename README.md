# MICE-COL
**Marco de caracterización del consumo energético residencial y de inferencia de electrodomésticos para hogares colombianos**  
*Residential energy consumption characterization and appliance inference framework for Colombian households.*

## Propósito
MICE-COL organiza una investigación reproducible para caracterizar el consumo eléctrico residencial en Colombia, integrar fuentes sobre hogares y electrodomésticos, construir perfiles temporales de cargas e inferir configuraciones plausibles de equipos a partir del consumo agregado.

El repositorio reúne documentación metodológica, datos publicables y sus metadatos, código de procesamiento, experimentos, validaciones y materiales para el artículo científico.

## Estado del proyecto
El repositorio está en fase de organización metodológica y consolidación. Las fases y versiones se registrarán en [el registro de fases y versiones](docs/project/phase_and_version_register.md). Ningún archivo se considerará validado o definitivo solo por estar almacenado aquí: cada conjunto de datos, perfil y resultado deberá tener procedencia, versión, estado de validación y reglas de uso documentados.

## Principio metodológico obligatorio
**RF-ER01 — Preservación del residual energético:** los perfiles y la energía de los electrodomésticos modelados no se ajustarán, escalarán ni redistribuirán para forzar el cierre del consumo agregado de referencia. El residual permanecerá como componente independiente y no explicado. Las combinaciones de equipos que excedan el consumo agregado se identificarán y penalizarán, descartarán o enviarán a revisión; nunca se corregirán deformando los perfiles. Véase [RF-ER01](docs/decisions/RF_ER01_residual_preservation.md).

## Estructura
- `docs/`: metodología, decisiones, diccionarios y registro de fases/versiones.
- `data/`: datos originales autorizados, procesados, de referencia y sintéticos.
- `src/`: implementación reusable de procesamiento, perfiles, balance, inferencia y evaluación.
- `notebooks/`: análisis exploratorio y experimentación reproducible.
- `models/`: configuraciones, registros y artefactos de modelos.
- `experiments/`: configuraciones y bitácoras de experimentos.
- `results/`: validaciones, métricas, predicciones y análisis de sensibilidad.
- `figures/`: figuras metodológicas, analíticas y del artículo.
- `tests/`: pruebas automáticas de integridad y reglas metodológicas.
- `article/`: manuscrito, bibliografía, tablas, figuras y material suplementario.

## Trazabilidad y publicación de datos
Cada conjunto de datos deberá indicar nombre y versión, fuente, fecha de consulta o generación, cobertura, unidad y resolución temporal, transformaciones, licencia o condiciones de uso, limitaciones y estado de validación. Los datos sintéticos y proyectados se identificarán como tales; no se presentarán como mediciones reales.

No se publicarán datos personales, credenciales, archivos de terceros sin autorización ni fuentes cuya licencia impida redistribuirlas. Cuando un archivo no pueda compartirse, se documentarán su referencia, acceso y procedimiento de transformación.

## Reproducibilidad
Los experimentos deberán registrar configuración, semilla aleatoria cuando aplique, versiones de datos y código, fecha de ejecución, métricas y ubicación de resultados. Las versiones del modelo, del código y de los datos se registrarán por separado.

## Licencia y citación
La licencia de código y datos aún no se ha definido. No se debe asumir autorización de reutilización hasta documentar las condiciones de cada fuente. Los metadatos de citación se completarán cuando se definan autores, título final y versión publicable.
