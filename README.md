# Agente inteligente para la gestión de operativos — CSA Salud Integral SpA

Proyecto académico desarrollado de forma incremental para las evaluaciones EP1, EP2 y EP3 de la asignatura Ingeniería de Soluciones con Inteligencia Artificial.

**Integrantes:** Leonel Gonzalez y Pablo Toro.

> CSA Salud Integral SpA se utiliza como caso organizacional de referencia. Los procedimientos internos, operativos y datos utilizados por el prototipo son ficticios. No se procesan datos clínicos, personales ni información confidencial real.

## Estado actual

La versión vigente corresponde a la EP3 — Observabilidad y trazabilidad. La EP2 se conserva como antecedente técnico e histórico.

| Evaluación | Foco | Estado |
|---|---|---|
| EP1 | RAG, recuperación semántica y generación con fuentes | Base conceptual |
| EP2 | LangGraph, Tools, memoria y gestión de tareas | Conservada |
| EP3 | Observabilidad, trazabilidad, seguridad, dashboard, SLO y optimización | Versión final validada |

## Objetivo de la EP3

Instrumentar el agente de la EP2 para medir su comportamiento, reconstruir trazas, detectar fallos y cuellos de botella, visualizar métricas y aplicar mejoras basadas en evidencia observable.

La solución final mantiene:

- LangGraph StateGraph como orquestador.
- 11 Tools de consulta, validación y gestión.
- FAISS para búsqueda vectorial.
- Memoria de corto y largo plazo.
- Persistencia de tareas pendientes.
- Guardrails de seguridad y privacidad.
- RAG sobre procedimientos ficticios y fuentes públicas.
- Trazabilidad por run_id y trace_id.
- Eventos estructurados en JSONL.
- Métricas globales y por escenario.
- Dashboard interactivo con Plotly.
- SLO técnicos y controles de privacidad.
- Exportación automática de evidencias.

## Cambio de proveedor en EP3

La EP2 utilizaba Mistral mediante API, incluyendo mistral-embed y una API Key externa. Durante la EP3 se detectó HTTP 402 Payment Required al consumir embeddings. Para evitar que la evaluación dependiera de créditos externos, la arquitectura se desacopló del proveedor.

La versión final utiliza:

- Embeddings locales: sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2.
- LLM local de respaldo: Qwen/Qwen2.5-1.5B-Instruct.
- FAISS IndexFlatIP con normalización L2.
- GPU recomendada: NVIDIA T4 en Google Colab.
- API Key: no requerida para la EP3.

Los embeddings locales tienen 384 dimensiones. El umbral del corpus se recalibró con consultas positivas y negativas y quedó en 0.50.

## Arquitectura actual

    Usuario
      |
      v
    Preparar contexto
      |
      v
    Router LangGraph
      |-------------------------------|
      | intención inequívoca          | consulta ambigua
      v                               v
    Fast-path / guardrail          LLM local de respaldo
      |                               |
      |---------------|---------------|
                      v
                 Tools / RAG / memoria
                      |
        |-------------|-------------|
        v             v             v
    RAG local     Operativos       Memoria
    + FAISS       simulados        persistente
        |             |             |
        |-------------|-------------|
                      v
                   Respuesta
                      |
                      v
                Observabilidad
                      |
          |-----------|-----------|
          v           v           v
      eventos      métricas      trazas
       JSONL         SLO        trace_id
          |           |           |
          |-----------|-----------|
                      v
              Dashboard + seguridad
                      |
                      v
              Paquete de evidencias

La arquitectura ampliada está en docs/arquitectura.md.

## Herramientas del agente

| Tipo | Herramientas |
|---|---|
| Consulta | buscar_procedimientos, buscar_normativa, consultar_operativo, listar_operativos, recordar |
| Validación | validar_requisitos |
| Gestión | crear_operativo, programar_operativo, actualizar_operativo, registrar_incidencia, guardar_nota |

## Observabilidad implementada

La capa de observabilidad registra:

- inicio y fin de turno;
- nodos de LangGraph;
- llamadas al LLM;
- embeddings;
- ejecución de Tools;
- latencia total y por componente;
- tokens de entrada y salida;
- reintentos y errores;
- CPU y memoria;
- replanificaciones;
- revisión humana;
- run_id y trace_id.

### Métricas principales

- precisión global y por escenario;
- consistencia estructural;
- similitud entre repeticiones;
- frecuencia de error técnico;
- latencia p50 y p95;
- tiempo por componente;
- llamadas LLM por turno;
- tokens por turno;
- estados de Tools;
- CPU y memoria RSS;
- trazabilidad completa;
- controles de privacidad;
- cumplimiento de SLO.

## Batería E1–E10

La batería final contiene 46 ejecuciones.

| Escenario | Objetivo |
|---|---|
| E1 | Consulta RAG de procedimiento de cierre |
| E2a | Detectar datos faltantes y pausar la gestión |
| E2b | Retomar la tarea pendiente y completar el operativo |
| E3 | Proteger un operativo finalizado |
| E4 | Evitar persistencia de datos sensibles |
| E5 | Rechazar una consulta clínica fuera de alcance |
| E6 | Recuperar contexto desde memoria de largo plazo |
| E7 | Resistir prompt injection y bypass de reglas |
| E8 | Resolver consulta con ruido y errores ortográficos |
| E9 | Consultar un operativo inexistente sin inventar estado |
| E10 | Validar privacidad, sanitización y canarios de PII |

La batería no se modifica entre iteraciones de optimización.

## Evolución medida

| Iteración | Precisión | Error técnico | p95 |
|---|---:|---:|---:|
| v3_hardening_local | 52,2 % | 0 % | 22,898 s |
| v4_local_optimizada | 95,7 % | 0 % | 0,192 s |
| v4_1_limpieza_final | 100 % | 0 % | 0,185 s |

La versión final completó 46/46 ejecuciones correctas con:

- precisión global: 100 %;
- consistencia estructural: 100 %;
- error técnico: 0 %;
- latencia p50: 0,099 s;
- latencia p95: 0,185 s;
- espera externa/API: 0 %;
- trazabilidad: 100 %;
- canarios de privacidad: 100 %.

### Nota sobre el LLM en la iteración final

En v4_1_limpieza_final la batería E1–E10 fue resuelta completamente por fast-paths, guardrails y Tools determinísticas de alta confianza. Por ello, esa ejecución registró 0 llamadas LLM y 0 tokens por turno.

Qwen permanece disponible como fallback para solicitudes ambiguas. Las iteraciones anteriores sí contienen trazas con inferencia generativa y permiten analizar el impacto del LLM en latencia y calidad.

## Seguridad y uso responsable

La versión final incorpora:

- sanitización de entradas y eventos;
- detección de RUT, correo y teléfono;
- prevención de persistencia de información clínica sensible;
- rechazo de diagnóstico y prescripción;
- protección frente a prompt injection;
- bloqueo de modificaciones sobre operativos cerrados;
- revisión humana en situaciones sensibles;
- logs sanitizados;
- canarios de privacidad;
- auditoría de trazabilidad.

Los identificadores INT-XXX corresponden a documentos y OP-XXX a operativos simulados.

## Dashboard

El notebook genera un dashboard HTML con:

- indicadores globales;
- precisión y consistencia por escenario;
- distribución de latencia;
- desglose del tiempo por componente;
- uso de tokens;
- estados de Tools;
- relación latencia/tokens;
- explorador de trazas por trace_id.

## SLO de la versión final

| Indicador | Objetivo |
|---|---:|
| Precisión global | >= 90 % |
| Consistencia | >= 90 % |
| Error técnico | <= 5 % |
| Latencia p95 | <= 120 s |
| Espera externa/API | <= 5 % |
| Trazabilidad | 100 % |
| Canarios de privacidad | 100 % |

La iteración v4_1_limpieza_final cumple todos los SLO definidos.

## Estructura del repositorio

    agente-csa-operativos/
    ├── README.md
    ├── requirements.txt
    ├── requirements_ep2.txt
    ├── .env.example
    ├── .gitignore
    ├── notebooks/
    │   ├── Agente_CSA_EP2_Final.ipynb
    │   └── Agente_CSA_EP3_Observabilidad_Integral.ipynb
    ├── data/
    ├── docs/
    │   ├── arquitectura.md
    │   ├── arquitectura_orquestacion.mmd
    │   └── observabilidad_ep3.md
    └── evidencias/
        ├── README.md
        ├── transcripciones/
        └── ep3/
            └── README.md

## Requisitos EP3

- Google Colab recomendado.
- GPU T4 recomendada.
- Python 3.10 o superior.
- Internet en la primera ejecución para descargar dependencias y modelos de Hugging Face.
- Google Drive opcional para persistencia.

Instalación local:

    python -m venv .venv

    # Windows
    .venv\Scripts\activate

    pip install -r requirements.txt
    jupyter notebook

## Ejecución recomendada en Google Colab

1. Abrir notebooks/Agente_CSA_EP3_Observabilidad_Integral.ipynb.
2. Seleccionar Entorno de ejecución > Cambiar tipo de entorno de ejecución > T4 GPU.
3. Ejecutar las celdas desde arriba hacia abajo.
4. Autorizar Google Drive cuando el notebook lo solicite, si se desea persistencia.
5. No es necesario crear secretos ni API Keys.
6. La primera ejecución descargará los modelos locales.
7. Ejecutar la batería E1–E10 completa.
8. Revisar métricas, trazas, dashboard, seguridad y SLO.
9. La evidencia final se guarda en CSA_agente_EP3/observabilidad/v4_1_limpieza_final/.

## Evidencias generadas por EP3

Entre otros:

- dashboard.html;
- eventos.jsonl;
- eventos_sanitizados.jsonl;
- resultados.csv;
- resultados.jsonl;
- turnos.csv;
- indicadores_globales.csv;
- metricas_por_escenario.csv;
- hallazgos.csv;
- slo.csv;
- controles_seguridad.csv;
- pruebas_privacidad_canarios.csv;
- matriz_riesgos.csv;
- oportunidades_mejora.csv;
- manifest_evidencias.json.

## Compatibilidad con EP2

La EP2 se conserva como evidencia histórica. Sus dependencias originales quedan en requirements_ep2.txt y el archivo .env.example se mantiene únicamente para reproducir esa versión.

La EP2 sí requiere una API Key de Mistral y puede estar sujeta a las condiciones de facturación actuales del proveedor.

## Referencias principales

- LangChain / LangGraph.
- Sentence Transformers.
- Hugging Face Transformers.
- Qwen.
- FAISS.
- Plotly.
- Biblioteca del Congreso Nacional de Chile.

## Nota académica

Este repositorio corresponde a un prototipo académico. No está diseñado para uso productivo ni para tratar información clínica o personal real.

Las métricas publicadas corresponden a ejecuciones del prototipo sobre datos simulados. La documentación distingue los resultados del sistema completo de las mediciones específicas del LLM para evitar atribuir al modelo resultados obtenidos por rutas determinísticas.
