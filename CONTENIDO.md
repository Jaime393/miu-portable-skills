# CONTENIDO — miu-portable-skills

Fecha de lectura: 2026-11-09. Solo lo verificado en los archivos del repo (main, HEAD 7b2213a6).

## Qué hay de sustancia

El repo no es una librería de skills. Es un **archivo de metodología y auditoría** de julio de 2026, con tres documentos y una tarea de limpieza. La sustancia real está en `registros/` (30.551 B de 34.503 B totales).

### 1. Auditoría ejecutiva (2026-07-04)

- **D_f** es la única métrica que, según la auditoría, sobrevive: falsificable contra datos públicos, reproducible, independiente. Aplicaciones citadas: box-counting, DFA, escalamiento urbano, conectómica, dinámica de fluidos.
- **Bibliografía:** "~107 citas académicas" en 8 tandas + EXOTIC, con DOI/ISBN verificable, según el documento. Dominios: complejidad estadística, redes, fractales, sincronización, caos, transiciones de fase, biología de escalamiento.
- **Rechazo formal de MIU_V12.0** (DOI 10.5281/zenodo.20547558): reintroduce K_i como métrica activa; afirma sin evidencia "capa de conciencia" y "latido planetario Ω_F=0.650483 Hz"; sin código, datos ni metodología reproducible. Veredicto del documento: NO VERIFICADO, NO INCORPORADO.
- **Regla de predicción:** solo es válida si se congela con timestamp ANTES de ver el dato observado. Las predicciones de MIU citadas (w_a, S_8, Σm_ν) nunca se congelaron, según el documento.
- **Anomalías medidas (según la tabla del documento):** Microbioma K_i esperado 0.618 / medido 0.508 (Δ −0.110); Corales esperado 0.396 / medido 0.596 (Δ +0.200). Sin fuente de medición en el documento.

### 2. NEXO genérico v1.1 (181 l.)

Protocolo de calibración epistémica Ω0–Ω6, clasificación de evidencia en 4 estados, 3 capas de detección de error, y la métrica de auto-monitoreo K_τ = φ⁻¹ × (evidencia_verificada / evidencia_total) × factor_dominio. El documento declara explícitamente que K_τ es heurística conversacional, no medición física ni métrica validada. Usa φ⁻¹ = 0.618 en contexto exploratorio (la misma convención que el Grimorio: llama φ a 0.618).

### 3. Metodología general (349 l., 2026-07-04)

Patrones: circularidad en métricas (B = f(A) → corr ≈ 1 por construcción), predicción vs ajuste, congelamiento pre-data, diagnóstico de errores. Reutilizable, sin atribución obligatoria, sin datos personales.

### 4. Limpieza: migración de modelos + cuarentena de test

12 de los 17 commits (10 jul 2026) ejecutan dos tareas: centralizar la selección de modelos y migrar los retirados (Groq/DeepSeek), y sacar artefactos de test de rutas productivas. Los archivos `config/*.yml`, el workflow y el README de fixtures son las descripciones de esas tareas, no su implementación.

## Qué NO hay (SÉ)

- **0 líneas de código.** Ninguna skill implementada, ningún router, ningún test ejecutable.
- **0 datasets.** Ningún CSV/JSON de datos.
- **0 licencias.**
- **0 verificaciones en vivo.** Todo lo afirmado es documento, no medición ejecutada en este repo.

## Números verificados en los archivos (SÉ)

| Número | Fuente |
|---|---|
| 10 archivos, 34.503 B | listado de raíz + subdirectorios, 2026-11-09 |
| 17 commits, 2026-07-03 → 2026-07-10 | `list_commits` main |
| 12 de 17 commits el 2026-07-10 | `list_commits` main |
| ~107 citas con DOI | AUDITORIA_EJECUTIVA_MIU.md §1 (afirmación del documento, no verificada aquí) |
| 1/12 nodos con DOI verificable | AUDITORIA_EJECUTIVA_MIU.md §2 (afirmación del documento) |
| 181 líneas NEXO, 349 líneas metodología | lectura directa de los archivos |
| 0 archivos de código | listado completo del repo |

## NO SÉ

- **Si las ~107 citas existen y son verificables.** El documento lo afirma; la base citada está en miu-portable-registry (otro repo, no verificado en esta minería).
- **Si los K_i medidos de Microbioma y Corales se midieron o se calcularon.** Sin fuente en el documento.
- **Si alguna skill existió alguna vez en este repo.** La historia de commits no muestra ninguna implementación; el README promete una estructura que nunca se creó.
- **Qué significa el pushed_at de noviembre de 2026** del censo SUELOS_FERTILES.md §5.1. Main termina el 10 de julio.
