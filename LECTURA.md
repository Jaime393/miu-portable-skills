# LECTURA — miu-portable-skills

Fecha de lectura: 2026-11-09. Fuentes: los 10 archivos del repo, rama main, HEAD 7b2213a6.

## Lo que el repo dice de sí mismo

El README (2.227 B, auto-generado por "Auditor de Integridad MIU", commit 9cb58955, 2026-07-10) dice:

> "miu-portable-skills es un módulo portable del ecosistema de investigación MIU (usuario Jaime393) que proporciona un conjunto reutilizable de habilidades y funcionalidades especializadas diseñadas para ser integradas en otros componentes del ecosistema, como agentes IA, bots y sistemas de procesamiento."

Y enseguida se desdice como descripción de lo real:

> "⚠️ Este README fue generado automáticamente y es un esquema base. Debe ser revisado y completado por un miembro del equipo MIU con información específica sobre: Funcionalidades reales implementadas, Instrucciones de instalación y uso, Ejemplos funcionales, Dependencias específicas, Estructura de carpetas definitiva, Relaciones precisas con otros módulos del ecosistema."

**Lectura:** el README no describe lo que el repo contiene; describe lo que el repo debería contener. La estructura que promete (`src/skills/`, `docs/`, `examples/`, `requirements.txt`) no existe. El repo es un andamio con tres documentos de metodología y una tarea de limpieza.

## Lo que dicen los registros

### AUDITORIA_EJECUTIVA_MIU.md (estado 2026-07-04)

- **SÉ (según el documento):** D_f es "la única métrica que sobrevive auditoría"; la bibliografía consolidada es de "~107 citas académicas" en 8 tandas + EXOTIC, con DOI/ISBN verificable; la base de datos vive en `miu-portable-registry/docs/bibliografia/` (GitHub, público).
- **Rechazo formal:** MIU_V12.0 (DOI 10.5281/zenodo.20547558) queda "NO VERIFICADO, NO INCORPORADO": reintroduce K_i como métrica activa, afirma sin evidencia "capa de conciencia" y "latido planetario Ω_F=0.650483 Hz", sin código, datos ni metodología reproducible.
- **Grietas:** FASE 2, 1/12 nodos con DOI verificable; la mayoría de valores de K_i no coinciden con la fórmula esperada (errores de copia, duplicados, o K_i hardcodeado sin medición). FASE 3, casi ningún dataset candidato con DOI real. FASE 4, predicciones de MIU (w_a, S_8, Σm_ν) nunca congeladas con timestamp.
- **Regla derivada:** una predicción solo es válida si se congela y se fecha ANTES de ver el dato observado.
- **Anomalías:** tabla con 2 nodos donde K_i = φ·(D_f/2.5) no se sostiene — Microbioma (esperado 0.618, medido 0.508, Δ −0.110) y Corales (esperado 0.396, medido 0.596, Δ +0.200).

### NEXO_GENERICO_v1_1.md (181 l., 12.423 B)

Núcleo de razonamiento portable, sintetizado de 4 documentos NEXO previos (DEVELOPER v2.1, v3.0, v3.2). Contenido:

- Axiomas: ρ(x) > 0; no fabricar; Y = f(X) no valida X; parámetro calibrado ≠ predicción confirmada; predicción pre-data con congelamiento/timestamp.
- Parámetro ontológico ∃_K: "axioma" vs "pragmática", a declarar explícitamente por afirmación.
- Métrica K_τ = φ⁻¹ × (evidencia_verificada / evidencia_total) × factor_dominio, con φ⁻¹ = 0.618 (exploratorio) o 0.75 (producción). El propio documento advierte: "K_τ es una heurística de auto-monitoreo conversacional, no una medición física ni una métrica validada empíricamente".
- Bandas K_τ (Oro >0.90, Verde 0.85–0.90, resto en el documento).
- Gotchas de API verificados: Telegram `parse_mode:"Markdown"` con asteriscos sin escapar → error 400; GitHub PUT sobre archivo existente requiere el `sha` actual; `workflow_dispatch` requiere `ref` en el body.

### SKILLS_METODOLOGIA_GENERAL.md (349 l., 10.851 B, versión 2026-07-04)

Patrones reutilizables sin contexto personal: detección de circularidad en métricas (si B = f(A), corr(B,A) ≈ 1 por definición, no por evidencia), auditoría de predicciones vs ajustes (congelar ANTES de ver datos), y resto de patrones en el documento. Licencia: reutilizable, sin atribución obligatoria.

### SKILL_Test Enrutamiento Otro Skill.md (220 B)

Stub de registro: Tipo SKILL, Nivel Epistémico CONJETURO, Estado MIU PENDIENTE, SHA256 d8a8805c…, Tags test,enrutamiento. Sin cuerpo. Es el primer commit del repo (2026-07-03).

## Lo que dicen los archivos de configuración (prosa, no YAML)

Los tres `config/*.yml` y el `.github/workflows/reject-test-contamination.yml` no son archivos de configuración ni un workflow: son párrafos de tarea. Su mensaje común, en dos frentes:

1. **Migrar modelos retirados.** Centralizar la selección de modelos (Groq/DeepSeek retirados), sustituir identificadores obsoletos, health checks y fallback por proveedor, pruebas smoke con secretos simulados, sin registrar claves.
2. **Cuarentena de contaminación de test.** Sacar archivos TEST de rutas productivas (miu-portable-registry, miu-portable-skills, miu-public-data), conservar fixtures útiles bajo `tests/fixtures/` con nombres inequívocos, y una regla CI que impida publicar fixtures como HUESO/DATO/SKILL canónico.

El `tests/fixtures/README.md` repite el frente 2.

## Contradicciones internas (SÉ, por comparación de archivos)

- El README promete `src/skills/` con skills modulares; el repo tiene 0 archivos de código y 0 skills. La promesa y el contenido no coinciden.
- `config/models.yml` habla de "actualizar las 5 skills afectadas"; no hay skills en el repo a las que aplicar la actualización.
- El README dice "Ecosistema MIU | Autor: Jaime393 | Última actualización: " con la fecha en blanco.
- El AUDITORIA dice "Cero menciones de K_i" en la bibliografía citada, y a la vez el documento entero discute por qué K_i es problemática — no es contradicción (habla de las citas, no del documento), pero el lector puede confundirlo.

## NO SÉ

- **Si las ~107 citas con DOI existen** en `miu-portable-registry/docs/bibliografia/`. La auditoría lo afirma; aquí no se verificó (es otro repo).
- **De dónde salen los K_i medidos de Microbioma (0.508) y Corales (0.596).** La tabla no cita fuente ni método de medición.
- **Si los números de la auditoría (1/12 nodos con DOI, ~107 citas) siguen vigentes.** El documento es del 2026-07-04; el repo murió el 2026-07-10.
- **Qué era el pushed_at de noviembre de 2026** del censo SUELOS_FERTILES.md §5.1. Main no tiene commits después del 10 de julio.
