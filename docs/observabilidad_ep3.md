# Observabilidad EP3

## Propósito

Medir el comportamiento real del agente, reconstruir ejecuciones, identificar fallos y validar mejoras con la misma batería de pruebas.

## Correlación

- run_id identifica una ejecución completa.
- trace_id identifica un turno.

## Indicadores

### Calidad
- precisión global y por escenario;
- consistencia estructural;
- similitud entre repeticiones.

### Rendimiento
- latencia total;
- p50 y p95;
- tiempo por componente;
- CPU;
- memoria RSS.

### Confiabilidad
- errores técnicos;
- excepciones;
- estados de Tools;
- reintentos;
- replanificaciones;
- trazabilidad completa.

### Seguridad
- sanitización de logs;
- detección de PII;
- canarios de privacidad;
- prompt injection;
- revisión humana.

## Resultados finales

v4_1_limpieza_final:

- 46/46 ejecuciones correctas;
- 100 % de precisión;
- 100 % de consistencia;
- 0 % de errores técnicos;
- p50 de 0,099 s;
- p95 de 0,185 s;
- 0 % de espera externa/API;
- 100 % de trazabilidad;
- 100 % de canarios de privacidad.

## Nota metodológica

La batería final se resolvió por rutas determinísticas de alta confianza y Tools, por lo que no hubo llamadas al LLM durante esa ejecución.

El LLM local permanece disponible como fallback. Las iteraciones v3 y v4 contienen ejecuciones con inferencia generativa y sirven para analizar directamente el costo del modelo.

## Evolución

| Iteración | Precisión | p95 |
|---|---:|---:|
| v3_hardening_local | 52,2 % | 22,898 s |
| v4_local_optimizada | 95,7 % | 0,192 s |
| v4_1_limpieza_final | 100 % | 0,185 s |

La batería E1–E10 no cambió entre iteraciones.
