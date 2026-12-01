# RF_V10 — resultados, interpretación y limitaciones

## Resultados macro Test
| Modelo | MAE macro (W) | RMSE macro (W) | R² promedio |
|---|---:|---:|---:|
| Random Forest | 1.395433 | 4.445318 | 0.486277 |
| HistGradientBoosting | 1.792435 | 4.498950 | 0.617477 |

RF obtuvo menor MAE macro; HGB mayor R² promedio. No hay superioridad universal en todas las métricas.

## RF por carga
| Carga | MAE (W) | RMSE (W) | R² |
|---|---:|---:|---:|
| Nevera | 4.389880 | 10.928654 | 0.871962 |
| Lavadora | 0.780202 | 4.546791 | 0.569044 |
| Televisor | 0.508583 | 1.591743 | 0.860755 |
| Sonido | 3.981405 | 9.780275 | -0.178067 |
| Aspiradora | 0.000287 | 0.006181 | 0.232210 |
| Licuadora | 0.069435 | 2.643163 | 0.533096 |
| Freidora | 0.038242 | 1.620415 | 0.514942 |

## Actividad RF (umbral 0.5 W)
| Carga | Precision | Recall | F1 |
|---|---:|---:|---:|
| Nevera | 0.940127 | 0.989550 | 0.964206 |
| Lavadora | 0.074746 | 0.975887 | 0.138857 |
| Televisor | 0.727714 | 0.998044 | 0.841706 |
| Sonido | 0.103378 | 0.926135 | 0.185995 |
| Aspiradora | 0 | 0 | 0 |
| Licuadora | 0.026730 | 1 | 0.052067 |
| Freidora | 0.022177 | 1 | 0.043393 |

Actividad por registro no es precisión de inventario por hogar. Clases raras muestran precision baja y métricas dominadas por prevalencia.

## Inventario potencial (326 hogares Test)
RF: promedio 5.809816 tipos/hogar, mediana 6. Presencia reportada: nevera, lavadora, televisor y sonido en 100%; aspiradora 0.3067%; licuadora 91.1043%; freidora 89.5706%. La contradicción con prevalencias de actividad por registro obliga a auditar la agregación y horizonte.

## Balance RF-ER01
Referencia media: 155.294582 kWh/mes; energía estimada RF de siete cargas: 18.731827 kWh; residual medio: 136.562756 kWh; 7 hogares con excedencia; exceso total 16.573367 kWh. No se fuerza cierre. Verificar compatibilidad temporal y unidades.

## Particiones y selección
Train: 783 hogares/33,825,600 filas; Validation: 195/8,424,000; Test: 326/14,083,200; intersecciones reportadas cero. RF_08 fue mejor candidato RF en Validation (MAE macro 1.466391 W). Grid manual, limitado, no exhaustivo.

## Conclusión
RF_V10 demuestra resultados experimentales de inferencia contextual de perfiles de potencia y genera inventarios potenciales; desempeño especialmente prometedor para nevera y televisor. No valida inventario físico por hogar. Priorizar auditoría temporal, agregación de presencia y comparabilidad energética antes de conclusiones fuertes.
