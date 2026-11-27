# Registro de fases y versiones

Este registro separa la fase metodológica, la versión de los datos, la versión del código y la iteración del modelo. No usar un único número de versión para representar objetos diferentes.

| Componente | Referencia conocida | Estado documental |
|---|---|---|
| Fases 2–3 | Bases residenciales e información de equipos consolidadas previamente | Preservadas como antecedentes; pendiente incorporar archivos y manifiestos verificados |
| BCER | Base Consolidada de Equipos Residenciales y matriz de perfiles/hábitos | Fuente de referencia; pendiente incorporar versión y diccionario definitivos |
| Fase 4 | Balance energético residencial | Versión consolidada previamente; pendiente verificar y registrar artefactos exactos |
| Fase 5 | Biblioteca V5 experimental, 11 equipos y escenarios | Experimental; no equivale a ground truth ni acredita por sí sola fidelidad temporal |
| Modelo | Random Forest (RF) | Iteraciones en desarrollo; registrar cada ejecución por separado |

## Reglas de registro
Cada versión nueva deberá indicar identificador y fecha, archivos de entrada y hashes, cambios, parámetros y supuestos, validaciones ejecutadas, limitaciones, responsable y commit de Git asociado.

## Convención recomendada
- Datos: `data_version` (por ejemplo, FASE5-V5).
- Código: `code_version` o commit SHA.
- Modelo: `model_version` (por ejemplo, RF-V5, si esa es la denominación metodológica aprobada).
- Experimento: `experiment_id` con fecha y configuración.

No inferir que una versión del script equivale a la versión metodológica del modelo. Registrar ambas dimensiones explícitamente.
