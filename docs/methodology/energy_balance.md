# Balance energético residencial

Para cada hogar (h), el consumo agregado de referencia se descompone en energía atribuible a los equipos considerados y un residual no explicado:

`E_DANE,h = E_modelada,h + E_residual,h`

`E_residual,h = E_DANE,h - E_modelada,h`

La energía modelada se calcula a partir de las cantidades estimadas y la energía mensual asociada a cada equipo, usando unidades y periodos compatibles.

## Interpretación del residual
El residual representa consumo no explicado por el inventario modelado: iluminación, cargas omitidas, otros usos eléctricos e incertidumbre del inventario o de los parámetros. No debe interpretarse exclusivamente como iluminación.

## Restricción
El residual se calcula como diferencia y permanece independiente. No se distribuye entre perfiles ni se usa para escalar potencias o deformar formas temporales. Véase RF-ER01.
