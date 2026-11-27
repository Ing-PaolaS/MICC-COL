# RF-ER01 — Preservación del residual energético no explicado

**Estado:** regla metodológica obligatoria para el desarrollo del modelo RF de MICE-COL.  
**Ámbito:** construcción de recetas, inferencia, selección de configuraciones y evaluación energética.

## Regla
No ajustar, escalar, redistribuir ni imputar la energía o los perfiles temporales de los 11 electrodomésticos modelados con el propósito de forzar el cierre del consumo agregado de referencia.

El residual permanecerá como componente independiente y no explicado. Puede representar iluminación, cargas omitidas del inventario, otros usos eléctricos e incertidumbre sobre cantidades, potencias, hábitos o fuentes. No se asumirá que corresponde exclusivamente a iluminación.

## Definiciones
Para un hogar (h):

`E_modelada,h = Σ_j (n_h,j × E_h,j)`

`E_residual,h = E_agregado,h − E_modelada,h`

- `E_agregado,h`: consumo agregado de referencia, en periodo y unidad documentados.
- `n_h,j`: cantidad estimada del equipo (j).
- `E_h,j`: energía mensual estimada del equipo (j).
- `E_residual,h`: componente no explicado.

## Tratamiento de casos
1. **Residual no negativo:** compatible respecto de esta restricción, sujeto a las demás validaciones.
2. **Residual negativo más allá de la tolerancia:** marcar la receta como energéticamente incompatible; penalizarla, descartarla o enviarla a revisión según el procedimiento documentado.
3. **Residual negativo dentro de tolerancia:** puede clasificarse como compatible por tolerancia numérica, dejando registrada la diferencia y la tolerancia.
4. **Consumo agregado faltante o no comparable:** estado indeterminado/no evaluable.

La tolerancia debe ser un parámetro explícito y justificado. No autoriza a modificar perfiles ni a ocultar diferencias sustantivas.

## Restricciones de implementación
- No multiplicar perfiles individuales por factores de cierre energético.
- No redistribuir el residual entre los 11 equipos.
- No generar un perfil temporal residual sin evidencia independiente de cargas y horarios.
- No modificar formas temporales para que una combinación coincida con el agregado mensual.
- Mantener trazabilidad de receta, cantidades, escenarios, energías, residual, tolerancia y estado.
- Distinguir incompatibilidad energética, errores numéricos y datos no comparables.

## Aplicación en el pipeline RF
La regla se aplica después de generar configuraciones candidatas y antes de aceptar la receta final. El control energético es una restricción de consistencia, no una instrucción para alterar las señales.

Registrar como mínimo: `energia_agregada_kWh_mes`, `energia_modelada_kWh_mes`, `residual_kWh_mes`, `residual_pct` cuando sea calculable, `tolerancia_balance`, `estado_balance` (compatible/incompatible/indeterminado), `regla_aplicada=RF-ER01`, `escenario_perfiles` y `motivo_rechazo`.

## Pruebas obligatorias
1. El perfil no cambia al aplicar el control de balance.
2. Una receta cuya energía modelada exceda el agregado más la tolerancia queda marcada como incompatible.
3. El residual positivo se conserva como residual, no se reparte entre equipos.
4. Una referencia agregada no válida produce estado indeterminado.
5. Los descartes conservan trazabilidad suficiente para reproducir la decisión.

## Consecuencia para Fase 5
La biblioteca de perfiles se valida por sus parámetros, forma temporal, eventos, integrales y trazabilidad. No se modifica para cerrar el balance de un hogar. Las incompatibilidades entre recetas y consumo agregado se resuelven en el modelo, sin deformar perfiles.

## Nota para el artículo
El residual representa consumo no explicado por el inventario de cargas considerado y posibles incertidumbres de datos y modelado. Su separación evita atribuir indebidamente a los equipos modelados la totalidad del consumo agregado residencial.
