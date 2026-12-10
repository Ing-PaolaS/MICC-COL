# MICC-COL — documentación técnica de RF_V10

**Estado:** versión experimental más reciente documentada.  
**Alcance:** regresión multisalida de perfiles de potencia, evaluación exploratoria de actividad y auditoría temporal/energética.

## 1. Formulación
- Predictores: potencia_ref_W, estrato, hora_sin, hora_cos, dia_horizonte.
- Salidas: nevera_W, lavadora_W, televisor_W, sonido_W, aspiradora_W, licuadora_W, freidora_W.
- Estrategia: MultiOutputRegressor, con estimador independiente por salida.
- Algoritmos: RandomForestRegressor y HistGradientBoostingRegressor.
- Horizonte: 30 días, un minuto por registro, 43.200 registros por hogar.

## 2. Configuraciones seleccionadas
**RF_08:** n_estimators=140; max_depth=24; min_samples_leaf=2; max_features=0.9. MAE macro de validación: 1,4663909244 W.

**GB_08 / HGB:** max_iter=140; max_leaf_nodes=31; learning_rate=0.08; l2_regularization=1.0. MAE macro de validación: 1,9099659763 W.

Selección entre 20 configuraciones predefinidas (10 por algoritmo), usando MAE macro de validación. Partición por hogar: 783 entrenamiento, 195 validación y 326 prueba (1.304 en total).

## 3. Resultados de prueba para regresión
| Métrica macro | RF | HGB |
|---|---:|---:|
| MAE (W) | 1,395433 | 1,792435 |
| RMSE (W) | 4,445318 | 4,498950 |
| R² promedio | 0,486277 | 0,617477 |

RF obtiene menores errores macro MAE y RMSE. HGB obtiene mayor R² promedio. La decisión depende de la métrica y del objetivo de uso; no se declara un ganador universal.

## 4. Auditoría temporal
- Hogares auditados: 326.
- Registros por hogar: 43.200.
- Registros totales: 14.083.200.
- Hogares con duplicados detectados: 0.
- Hogares con discontinuidad detectada: 0.
- Hogares con integridad temporal básica: 326.

## 5. Predicciones negativas
RF presentó cero predicciones negativas en las siete salidas evaluadas. HGB presentó predicciones negativas en varias categorías. La salida original de HGB y la variante con truncamiento en cero se conservan como resultados distintos; el truncamiento no debe ocultar el comportamiento del modelo original.

## 6. Balance energético y RF-ER01
Consumo de referencia promedio: 155,294582 kWh/hogar. Energía original media estimada para las siete cargas: 37,463653 kWh/hogar con RF y 37,298743 kWh/hogar con HGB. Se reportaron 23 hogares con excedencia para RF y 17 para HGB en los resultados originales disponibles. Exceso acumulado: 213,820466 kWh (RF) y 192,897187 kWh (HGB original). Para HGB truncado a cero se reportaron 17 hogares y 199,812622 kWh de exceso acumulado.

RF-ER01: no ajustar, escalar ni redistribuir perfiles para forzar el cierre con el consumo agregado. El residual permanece como componente independiente no explicado; los excesos se identifican y conservan para evaluación.

## 7. Clasificación exploratoria de actividad
- Umbral: 0,5 W.
- Evaluación reportada: muestra de 100.000 registros de Test.
- HGB supera a RF en F1 para lavadora, televisor, aspiradora y freidora de aire; RF supera a HGB en nevera, equipo de sonido y licuadora.
- La actividad estimada es una etiqueta derivada de potencia predicha y umbral; no equivale a verificación de tenencia física.
- Accuracy debe interpretarse con cautela ante el desbalance de clases.

## 8. Interpretación y limitaciones
MICC-COL produce perfiles sintéticos condicionados por el consumo mensual de referencia y variables contextuales. potencia_ref_W = kWh_mes × 1000 / 720 es una potencia promedio equivalente sobre 30 días, no una medición instantánea de potencia agregada. Las estimaciones de actividad y composición residencial son inferencias del modelo, no observaciones directas del inventario de cada hogar.

## 9. Artefactos pendientes
No se dispone aquí del script fuente completo RF_V10, los archivos serializados de los modelos ni el conjunto íntegro de predicciones y datos de entrada autorizados. Esta documentación no afirma que esos artefactos hayan sido cargados. Para completar la publicación reproducible se deben incorporar los archivos originales, dependencias, instrucciones de ejecución, metadatos y hashes, previa verificación de licencias y ausencia de información sensible.
