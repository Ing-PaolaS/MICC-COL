# Registro de fases y versiones — MICC-COL

Este registro separa la fase metodológica, la versión de los datos, la versión del código y la iteración del modelo.

| Componente | Referencia | Estado |
|---|---|---|
| Marco | Modelo de Inferencia Contextual de Cargas para Colombia (MICC-COL) | Nombre vigente del proyecto y artículo |
| Fuentes | DANE, UPME, XM y BCER | Integradas en el marco metodológico; archivos y licencias se documentan individualmente |
| BCER | Base Consolidada de Equipos Residenciales | Base de conocimiento técnica; inventario, diccionario y fuentes trazables |
| Fases 2–3 | Caracterización residencial y composición de cargas | Antecedentes metodológicos |
| Fase 4 | Balance energético residencial | Se aplica RF-ER01 y se conserva residual independiente |
| Fase 5 | Perfiles sintéticos residenciales | 30 días a resolución de un minuto; no son mediciones reales |
| Modelo | RF_V10 | Última versión experimental documentada |
| Regresión | RF y HGB | Comparación multisalida; RF menor MAE/RMSE macro, HGB mayor R² promedio |
| Clasificación | RF y HGB | Evaluación exploratoria con umbral 0,5 W; resultados diferenciados por categoría |

## RF_V10 — estado documentado
- 1.304 hogares: 783 entrenamiento, 195 validación y 326 prueba.
- 43.200 registros por hogar (30 días, resolución de un minuto).
- Cinco predictores: potencia_ref_W, estrato, hora_sin, hora_cos, dia_horizonte.
- Siete salidas: nevera, lavadora, televisor, sonido, aspiradora, licuadora y freidora de aire.
- RF_08 y GB_08 seleccionados entre 20 configuraciones mediante MAE macro de validación.
- Test macro: RF MAE 1,395433 W, RMSE 4,445318 W, R² 0,486277; HGB MAE 1,792435 W, RMSE 4,498950 W, R² 0,617477.
- Auditoría Test: 326 hogares, 14.083.200 registros, sin duplicados ni discontinuidades detectadas.
- RF sin predicciones negativas en las siete salidas; HGB con predicciones negativas en varias salidas.
- RF-ER01 preserva el residual y prohíbe modificar perfiles para forzar cierre energético.

## Reglas de registro
Cada versión nueva deberá indicar identificador y fecha, archivos de entrada y hashes, cambios, parámetros y supuestos, validaciones, limitaciones, responsable y commit de Git asociado.

## Convención
- Datos: data_version.
- Código: code_version o commit SHA.
- Modelo: model_version (por ejemplo, RF_V10).
- Experimento: experiment_id con fecha y configuración.

Una versión del script no equivale necesariamente a una versión metodológica del modelo. Registrar ambas dimensiones explícitamente.
