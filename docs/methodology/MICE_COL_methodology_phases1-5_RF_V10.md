# Metodología consolidada MICE-COL (Fases 1–5) — borrador de trabajo

> Consolidado del historial de investigación y RF_V10. Los detalles aún no cotejados con archivos fuente se marcan como pendientes de confirmación.

## Objetivo
Desarrollar y evaluar inferencia contextual de perfiles de potencia y composición potencial de cargas residenciales colombianas a partir de consumo agregado de referencia y variables socio-residenciales y temporales, preservando un residual energético independiente.

## Fase 1 — Fuentes y consolidación
Recopilación y armonización de fuentes estadísticas residenciales/energéticas, caracterización socioeconómica y residencial, consumos de referencia y fichas técnicas de electrodomésticos. BCER (Base Consolidada de Equipos Residenciales) organiza atributos técnicos y fuentes, priorizando unidades de potencia en W, distinguiendo potencia nominal y potencia promedio estimada. Pendiente adjuntar la BCER final y trazabilidad/citas exactas de las fuentes.

## Fase 2 — Curación y estandarización
Normalización de variables, unidades, nombres, atributos, fuentes y reglas de calidad; preparación de variables de referencia/contexto. En RF_V10, potencia_ref_W se deriva de kWh mensual de referencia / 720 (30×24 h). Debe verificarse compatibilidad temporal de la referencia.

## Fase 3 — Preparación y particiones
Particiones disjuntas por hogar para evitar fuga de información. RF_V10 reporta Train: 783 hogares, 33,825,600 filas; Validation: 195 hogares, 8,424,000 filas; Test: 326 hogares, 14,083,200 filas; intersecciones cero. Límites de filas para ajustes/métricas: 350,000 Train; 100,000 Validation; 100,000 Test. Variables: potencia_ref_W, estrato, hora_sin, hora_cos, dia_horizonte. Targets: nevera_W, lavadora_W, televisor_W, sonido_W, aspiradora_W, licuadora_W, freidora_W.

## Fase 4 — Modelado
Comparación de Random Forest y HistGradientBoosting mediante MultiOutputRegressor; 20 configuraciones predefinidas (10 por familia), no búsqueda exhaustiva. Selección mediante MAE macro (promedio equitativo de MAE de las siete cargas) en Validation. RF_08: 140 estimadores, profundidad 24, hoja mínima 2, max_features 0.9; MAE macro Validation 1.466391 W. HGB_08: 140 iteraciones, 31 hojas, learning_rate 0.08, regularización L2 1; MAE macro Validation 1.909966 W. Los modelos elegidos se refit en Train y Test queda reservado.

## Fase 5 — Evaluación e inferencia
Regresión: MAE, RMSE y R² por carga y macro. Actividad: umbral estricto >0.5 W, matrices de confusión, Precision, Recall, F1 y Accuracy; Accuracy no es informativa en cargas extremadamente raras. Inventario potencial se agrega sobre el horizonte; regla y cobertura temporal requieren auditoría. Balance RF-ER01 compara energía estimada de las siete cargas con la referencia y mantiene el residual sin forzar cierre.

## RF-ER01
No ajustar, escalar ni redistribuir perfiles o energía para forzar cierre energético. El residual representa componente no explicado (iluminación, cargas omitidas, incertidumbre de inventario y otros usos). Excedencias se reportan/penalizan, no se corrigen deformando perfiles.

## Limitaciones computacionales y de alcance
- Grid limitado a 20 configuraciones manuales; no exhaustivo.
- Muestras limitadas por partición para ajuste y métricas por registro; Test inventario se generó para 326 hogares completos disponibles.
- Procesamiento de grandes perfiles requiere persistencia/checkpoints y almacenamiento en Drive.
- Métricas por registro no equivalen a exactitud de inventario por hogar.
- No hay validación física independiente del inventario real de los hogares en esta ejecución.
- Solo se modelan siete cargas y las variables/contexto disponibles; cargas no modeladas permanecen en el residual.
- Resultados son inferencias potenciales, no medición directa ni prueba de causalidad.
- Representatividad nacional requiere validar cobertura y fuente de datos.

## Auditoría pendiente
Integridad de los 43,200 minutos por hogar (únicos, faltantes, continuidad); discrepancia entre actividad por registro e inventario; extracción de muestra Test; predicciones negativas; comparabilidad del consumo mensual con el horizonte; confirmar fuentes, transformaciones, software, versiones y hardware.

## Archivos por aportar para completar la trazabilidad
BCER final; fuentes y anexos; notebook RF_V10; paquete de resultados; definición de referencia kWh; código exacto de agregación/inventario y energía; split por hogar; versiones anteriores/bitácora; environment/requirements y semilla.
