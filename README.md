# MICC-COL
**Modelo de Inferencia Contextual de Cargas para Colombia**

## Propósito
MICC-COL es un marco híbrido de analítica de datos, modelamiento físico y energético, caracterización estadística y aprendizaje automático para estimar perfiles sintéticos de siete categorías de cargas residenciales a partir de información agregada de consumo y variables socio-residenciales en Colombia.

Integra cuatro fuentes principales: DANE (contexto socioeconómico y hogares), UPME (referencias de consumo y comportamiento energético), XM (contexto del sistema y consumo agregado) y BCER (Base Consolidada de Equipos Residenciales con parámetros técnicos de equipos comercializados en Colombia).

El modelo no reconstruye mediciones individuales observadas ni confirma la tenencia física de cada equipo. Produce estimaciones contextuales y perfiles sintéticos bajo supuestos explícitos.

## Alcance de inferencia
1. **Estimación continua de potencia:** perfiles por categoría de carga, evaluados mediante métricas de regresión.
2. **Clasificación exploratoria de actividad:** identificación de registros activos/inactivos mediante umbrales de potencia y criterios de duración.
3. **Interpretación contextual de composición:** patrones estimados como indicios de composición potencial del hogar, no como inventario físico verificado.

Es un enfoque complementario a NILM convencional. En RF_V10, la entrada principal considera consumo mensual de referencia y contexto socio-residencial, no una señal agregada de alta frecuencia con eventos eléctricos medidos.

## Categorías de carga RF_V10
- nevera_W
- lavadora_W
- televisor_W
- sonido_W
- aspiradora_W
- licuadora_W
- freidora_W

## Estado experimental: RF_V10
RF_V10 es la versión experimental más reciente documentada en esta actualización. Se compararon dos algoritmos de regresión multisalida con estimadores independientes por variable objetivo:
- **Random Forest (RF), configuración RF_08:** n_estimators=140, max_depth=24, min_samples_leaf=2, max_features=0.9.
- **HistGradientBoosting (HGB), configuración GB_08:** max_iter=140, max_leaf_nodes=31, learning_rate=0.08, l2_regularization=1.0.

Se evaluaron 20 configuraciones predefinidas (10 por algoritmo), con selección basada en MAE macro de validación. Predictores: potencia_ref_W, estrato, hora_sin, hora_cos y dia_horizonte.

### Datos y partición
- Población caracterizada: 76.990 hogares.
- Hogares con referencia de consumo: 65.097; sin referencia: 11.893.
- Muestra experimental: 1.304 hogares.
- Partición por hogar: entrenamiento 783, validación 195 y prueba 326.
- Horizonte: 30 días a resolución de un minuto (43.200 registros por hogar).
- Test auditado: 14.083.200 registros (326 × 43.200).

potencia_ref_W se calcula como kWh_mes × 1000 / 720. Es una potencia promedio equivalente sobre 30 días, no una medición instantánea de potencia agregada.

### Resultados de regresión en Test
| Métrica macro | Random Forest | HistGradientBoosting |
|---|---:|---:|
| MAE (W) | 1,395433 | 1,792435 |
| RMSE (W) | 4,445318 | 4,498950 |
| R² promedio | 0,486277 | 0,617477 |

RF presenta menor MAE y RMSE macro; HGB presenta mayor R² promedio. No existe un ganador universal para todas las métricas.

### Integridad y consistencia energética
La auditoría de Test verificó 326 hogares, 43.200 registros por hogar, sin duplicados ni discontinuidades detectadas. RF produjo predicciones no negativas para las siete salidas en los 14.083.200 registros. HGB presentó predicciones negativas en varias salidas; los resultados originales y la variante truncada a cero se conservaron diferenciados.

La regla RF-ER01 prohíbe ajustar, escalar o redistribuir perfiles para forzar el cierre del consumo agregado. El residual se conserva como componente independiente no explicado. El consumo de referencia promedio fue 155,294582 kWh/hogar; la energía media original de las siete cargas fue 37,463653 kWh con RF y 37,298743 kWh con HGB. Se registraron excedencias, que no se corrigen deformando perfiles.

### Clasificación exploratoria de actividad
La actividad se examinó con un umbral de 0,5 W. En la muestra de 100.000 registros reportada para las métricas de clasificación, HGB obtuvo mejores valores de F1 en lavadora, televisor, aspiradora y freidora de aire; RF fue mejor en nevera, equipo de sonido y licuadora. Esta evaluación es distinta de la regresión y debe interpretarse considerando el desbalance entre estados activos e inactivos.

## Principios metodológicos
- Los perfiles generados son sintéticos/estimados, no mediciones reales.
- La actividad estimada no demuestra tenencia física del electrodoméstico.
- El residual energético permanece independiente; no se distribuye artificialmente entre cargas.
- Los excesos respecto al consumo agregado se registran y evalúan, no se corrigen deformando señales.
- Se preserva la procedencia de datos observados, derivados y estimados.
- Las métricas de regresión y clasificación se reportan como tareas distintas.

## Estructura del repositorio
- docs/: metodología, decisiones, diccionarios y registro de versiones.
- data/: datos autorizados, procesados, de referencia y sintéticos.
- src/: implementación reusable.
- notebooks/: análisis exploratorio y experimentación.
- models/: configuraciones y artefactos de modelos.
- experiments/: configuraciones y bitácoras.
- results/: métricas, predicciones y validaciones.
- figures/: figuras metodológicas y del artículo.
- tests/: pruebas de integridad y reglas metodológicas.
- article/: manuscrito y material suplementario.

## Reproducibilidad y disponibilidad
Los experimentos deben registrar versiones de datos y código, parámetros, semilla cuando aplique, fecha, métricas, hashes y commit asociado. No se publicarán datos personales, credenciales ni fuentes de terceros sin autorización. Esta actualización documenta decisiones y resultados disponibles, pero no incluye el script fuente completo RF_V10, modelos serializados ni conjuntos íntegros de entrada/predicción: esos artefactos no están disponibles aquí en una forma verificable para cargarlos. No se afirma que el repositorio ya contenga una implementación ejecutable reproducible.

La licencia de código y datos sigue pendiente de definición. No debe asumirse autorización de redistribución de fuentes externas.

## Registro de versiones
Véase docs/project/phase_and_version_register.md y docs/model/RF_V10.md.
