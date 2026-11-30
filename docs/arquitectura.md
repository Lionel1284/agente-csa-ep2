# Arquitectura y orquestación — EP3

La EP3 conserva el agente de la EP2, pero desacopla la solución de la API de Mistral y agrega una capa transversal de observabilidad.

## Componentes principales

- LangGraph StateGraph: orquestación.
- Fast-paths determinísticos: intenciones inequívocas.
- LLM local de respaldo: Qwen/Qwen2.5-1.5B-Instruct.
- Embeddings locales: sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2.
- FAISS: recuperación semántica.
- Tools: lectura, validación, escritura y memoria.
- Memoria de corto y largo plazo.
- Persistencia de tarea pendiente.
- Observabilidad: eventos, métricas, trazas, recursos, seguridad, SLO y dashboard.

## Flujo

    Usuario
      |
      v
    Preparar contexto
      |
      v
    Router
      |--------------------------|
      | inequívoca               | ambigua
      v                          v
    Fast-path                  Qwen local
      |                          |
      |------------|-------------|
                   v
                 Tools
      |------------|------------|
      v            v            v
    RAG/FAISS   Operativos    Memoria
      |            |            |
      |------------|------------|
                   v
                Respuesta
                   |
                   v
              Observabilidad
      |------------|------------|
      v            v            v
    eventos      métricas      trazas
    JSONL          SLO        trace_id
                   |
                   v
             Dashboard/seguridad

## Observabilidad

Cada turno recibe un trace_id y cada ejecución completa un run_id.

Se registran nodo, escenario, latencia, estado, tokens, errores, Tools, CPU, memoria, revisión humana y replanificación.

## RAG

- chunk_size = 450
- chunk_overlap = 80
- embeddings locales de 384 dimensiones
- FAISS IndexFlatIP con normalización L2
- umbral del corpus = 0.50

El umbral fue recalibrado con consultas pertinentes e irrelevantes.

## Seguridad

- separación INT-* / OP-*;
- control de PII;
- sanitización de logs;
- rechazo de consultas clínicas;
- guardrails de escritura;
- bloqueo de operativos finalizados;
- pruebas de prompt injection;
- canarios de privacidad;
- revisión humana.

## Iteraciones

- v3_hardening_local: primera versión completamente local.
- v4_local_optimizada: fast-paths y mejoras de parsing.
- v4_1_limpieza_final: variantes lingüísticas y limpieza de auditoría.

La batería E1–E10 se mantuvo constante.
