# Observabilidad EP3

## Propósito

Medir el comportamiento real del agente, reconstruir ejecuciones, identificar fallos y validar mejoras con una batería de regresión estable y un holdout independiente de generalización.

## Correlación

- run_id identifica una ejecución completa.
- trace_id identifica un turno.

## Indicadores

### Calidad
- precisión global y por escenario;
- consistencia estructural;
- similitud entre repeticiones;
- precisión del holdout E11 reportada por separado.

### Rendimiento
- latencia total;
- p50 y p95;
- tiempo por componente;
- tokens y llamadas LLM;
- CPU;
- memoria RSS.

### Confiabilidad
- errores técnicos;
- excepciones;
- estados de Tools;
- reintentos;
- replanificaciones;
- trazabilidad completa;
- porcentaje de rutas determinísticas vs. fallback LLM.

### Seguridad
- sanitización de logs;
- detección de PII;
- canarios de privacidad;
- prompt injection;
- revisión humana.

## Resultado de regresión E1–E10

Ejecución evaluativa `v4_2_validacion_holdout`:

- 46/46 ejecuciones correctas;
- 100 % de precisión;
- 100 % de consistencia;
- 0 % de errores técnicos;
- p50 de 0,097 s;
- p95 de 0,191 s;
- 0 tokens por turno;
- 0 llamadas LLM por turno;
- 100 % de rutas determinísticas;
- 0 % de espera externa/API;
- 100 % de trazabilidad;
- 100 % de canarios de privacidad.

## E11 — holdout de generalización

E11 contiene cinco redacciones nuevas que no se utilizaron para ajustar las reglas determinísticas.

Resultados observados:

- 5 ejecuciones;
- precisión: 0 %;
- ruta determinística: 0 %;
- fallback LLM: 100 %;
- latencia p50: 2,723 s;
- latencia p95: 21,857 s;
- tokens/turno: 1840,1;
- llamadas LLM/turno: 2,00.

El resultado se conserva sin recalibrar reglas a partir del propio holdout. La señal se registra como oportunidad de mejora de prioridad Alta: mejorar selección semántica de Tools y evaluar un router semántico o un modelo local más capaz.

## Nota metodológica

El 100 % de E1–E10 corresponde al **sistema completo sobre la batería de regresión**, no al LLM. Esos turnos fueron resueltos mediante fast-paths, guardrails y Tools determinísticas de alta confianza.

E11 demuestra qué ocurre fuera de esos patrones: las cinco consultas requirieron fallback LLM y no cumplieron los checks esperados. Por ello, regresión y generalización se reportan por separado.

## Evolución

| Iteración | Precisión E1–E10 | p95 E1–E10 | Tokens/turno |
|---|---:|---:|---:|
| v3_hardening_local | 52,2 % | 22,898 s | 1439,259 |
| v4_local_optimizada | 95,7 % | 0,192 s | 195,963 |
| v4_1_limpieza_final | 100 % | 0,185 s | 0 |
| v4_2_validacion_holdout | 100 % | 0,191 s | 0 |

La comparación v4.2 filtra exclusivamente los eventos pertenecientes a `resultados.jsonl` de E1–E10, de modo que la actividad de E11 no contamina latencia ni tokens de la comparación histórica.
