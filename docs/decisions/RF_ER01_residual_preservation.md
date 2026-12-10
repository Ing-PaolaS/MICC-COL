# RF-ER01 — Preservación del residual energético no explicado

**Estado:** regla metodológica obligatoria para MICC-COL.  
**Ámbito:** construcción de escenarios, inferencia, selección de configuraciones y evaluación energética.

## Regla
No ajustar, escalar, redistribuir ni imputar la energía o los perfiles temporales de las cargas modeladas con el propósito de forzar el cierre del consumo agregado de referencia.

RF_V10 evalúa siete categorías: nevera, lavadora, televisor, equipo de sonido, aspiradora, licuadora y freidora de aire. El número de categorías puede cambiar en futuras versiones, pero la regla de preservación del residual permanece.

El residual se conserva como componente independiente y no explicado. Puede representar iluminación, cargas omitidas del inventario, otros usos eléctricos e incertidumbre sobre cantidades, potencias, hábitos o fuentes. No se asume que corresponda exclusivamente a iluminación.

## Definiciones
E_modelada,h = suma_j (n_h,j × E_h,j)  
E_residual,h = E_agregado,h − E_modelada,h

- E_agregado,h: consumo agregado de referencia, en periodo y unidad documentados.
- n_h,j: cantidad estimada de unidades de la categoría j.
- E_h,j: energía mensual estimada por unidad de la categoría j.
- E_residual,h: componente energético no explicado.

## Tratamiento
1. Residual no negativo: compatible respecto de esta restricción, sujeto a otras validaciones.
2. Residual negativo más allá de la tolerancia: configuración energéticamente incompatible; penalizar, descartar o enviar a revisión según el procedimiento documentado.
3. Residual negativo dentro de tolerancia: puede clasificarse como compatible por tolerancia numérica, dejando registrada la diferencia.
4. Consumo agregado faltante o no comparable: estado indeterminado/no evaluable.

La tolerancia debe ser explícita y justificada. No autoriza a modificar perfiles ni ocultar diferencias sustantivas.

## Restricciones de implementación
- No multiplicar perfiles individuales por factores de cierre energético.
- No redistribuir el residual entre las cargas modeladas.
- No generar un perfil temporal residual sin evidencia independiente.
- No modificar formas temporales para que una combinación coincida con el agregado mensual.
- Mantener trazabilidad de configuración, cantidades, escenarios, energías, residual, tolerancia y estado.
- Distinguir incompatibilidad energética, errores numéricos y datos no comparables.

## Aplicación y pruebas
El control energético es una restricción de consistencia, no una instrucción para alterar señales. Registrar energia_agregada_kWh_mes, energia_modelada_kWh_mes, residual_kWh_mes, residual_pct cuando sea calculable, tolerancia_balance, estado_balance, regla_aplicada=RF-ER01, escenario_perfiles y motivo_rechazo.

Pruebas obligatorias: el perfil no cambia al aplicar el balance; una configuración que exceda el agregado más la tolerancia queda marcada incompatible; el residual positivo no se reparte; una referencia no válida produce estado indeterminado; y los descartes conservan trazabilidad reproducible.

## Nota para el artículo
El residual representa consumo no explicado por el conjunto de cargas considerado y posibles incertidumbres de datos y modelado. Su separación evita atribuir indebidamente a las cargas modeladas la totalidad del consumo agregado residencial.
