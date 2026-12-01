# Evidencias EP3 — Observabilidad

## Ejecución evaluativa vigente

`v4_2_validacion_holdout`

La lógica funcional estable corresponde a `v4_1_limpieza_final`. v4.2 agrega E11 como holdout independiente de generalización y la medición de rutas determinísticas vs. fallback LLM.

## Regresión E1–E10

- 46/46 ejecuciones correctas.
- Precisión: 100 %.
- Consistencia: 100 %.
- Error técnico: 0 %.
- Latencia p50: 0,097 s.
- Latencia p95: 0,191 s.
- Tokens/turno: 0.
- Llamadas LLM/turno: 0.
- Ruta determinística: 100 %.
- Fallback LLM: 0 %.
- Trazabilidad: 100 %.
- Canarios de privacidad: 100 %.

## Holdout E11

- 5 ejecuciones.
- Precisión: 0 %.
- Ruta determinística: 0 %.
- Fallback LLM: 100 %.
- Latencia p50: 2,723 s.
- Latencia p95: 21,857 s.
- Tokens/turno: 1840,1.
- Llamadas LLM/turno: 2,00.

El resultado de E11 se conserva sin reajustar reglas específicas a partir del holdout. Se registra como oportunidad de mejora de prioridad Alta.

## Evidencias estáticas incluidas

- `indicadores_globales.csv`
- `metricas_por_escenario.csv`
- `slo.csv`
- `controles_seguridad.csv`
- `comparacion_iteraciones.csv`
- `rutas_ejecucion.csv`
- `resumen_holdout.csv`
- `oportunidades_mejora.csv`

El notebook ejecutado conserva además las salidas detalladas, trazas, dashboard y los artefactos generados en Colab. Los archivos voluminosos como `dashboard.html` y JSONL de eventos no se duplican en GitHub para mantener el repositorio liviano.
