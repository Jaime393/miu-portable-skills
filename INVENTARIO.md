# INVENTARIO — miu-portable-skills

Fecha de lectura: 2026-11-09. Fuente: GitHub API, rama main, HEAD 7b2213a6 (2026-07-10T18:38:49Z).
Repo: Jaime393/miu-portable-skills. Estado: muerto (último commit 2026-07-10).

## Resumen

- **Archivos: 10. Total: 34.503 B.**
- **Código: 0 archivos.** No hay ningún `.py`, `.js` ni ejecutable.
- **Documentos: 4** en `registros/` (30.551 B, el 88,5 % del repo).
- **Prosa con extensión de configuración: 4** (3 en `config/`, 1 en `.github/workflows/`).
- **README: 1** (2.227 B), auto-generado, esquema base con placeholders.
- **Fixture: 1** (`tests/fixtures/README.md`, 321 B).

## Árbol

```
miu-portable-skills/
├── README.md                                  2.227 B
├── .github/workflows/
│   └── reject-test-contamination.yml            277 B
├── config/
│   ├── llm_models.yml                         436 B
│   ├── model_registry.yml                     400 B
│   └── models.yml                             291 B
├── registros/
│   ├── AUDITORIA_EJECUTIVA_MIU.md           7.057 B
│   ├── NEXO_GENERICO_v1_1.md                12.423 B
│   ├── SKILLS_METODOLOGIA_GENERAL.md        10.851 B
│   └── SKILL_Test Enrutamiento Otro Skill.md  220 B
└── tests/fixtures/
    └── README.md                              321 B
```

## Qué es cada archivo (SÉ, leído)

| Archivo | Tamaño | Qué es |
|---|---|---|
| `README.md` | 2.227 B | Descripción del módulo como "librería de skills modular". Generado automáticamente ("Auditor de Integridad MIU"). Admite que es esquema base con placeholders. El árbol que promete (`src/skills/`, `docs/`, `examples/`, `requirements.txt`) **no existe** en el repo. |
| `config/llm_models.yml` | 436 B | **No es YAML.** Párrafo de prosa: tarea de centralizar la selección de proveedores/modelos, migrar referencias a modelos Groq/DeepSeek retirados, añadir pruebas smoke con secretos simulados. |
| `config/model_registry.yml` | 400 B | **No es YAML.** Párrafo de prosa: centralizar selección y failover de modelos, inventariar skills dependientes de modelos retirados, health checks sin credenciales reales. |
| `config/models.yml` | 291 B | **No es YAML.** Párrafo de prosa: centralizar selección de modelos, sustituir Groq/DeepSeek retirados, "actualizar las 5 skills afectadas" (ver NO SÉ: no hay skills en el repo). |
| `registros/AUDITORIA_EJECUTIVA_MIU.md` | 7.057 B | Auditoría ejecutiva, estado 2026-07-04. D_f como única métrica que sobrevive; ~107 citas con DOI; rechazo formal de MIU_V12.0; grietas en fases 2–4; 2 anomalías (microbioma, corales). |
| `registros/NEXO_GENERICO_v1_1.md` | 12.423 B, 181 l. | Núcleo de razonamiento portable v1.1: protocolo Ω0–Ω6, métrica K_τ, 4 estados de evidencia, 3 capas de detección de error. Sintetizado de 4 documentos NEXO previos. |
| `registros/SKILLS_METODOLOGIA_GENERAL.md` | 10.851 B, 349 l. | Patrones de metodología general: detección de circularidad, auditoría de predicciones vs ajustes, congelamiento pre-data. Versión 2026-07-04. |
| `registros/SKILL_Test Enrutamiento Otro Skill.md` | 220 B | Stub de registro SKILL: frontmatter (Tipo SKILL, Nivel Epistémico CONJETURO, Estado MIU PENDIENTE, SHA256, Tags test,enrutamiento). Sin cuerpo. |
| `.github/workflows/reject-test-contamination.yml` | 277 B | **No es un workflow.** Párrafo de prosa: eliminar o archivar archivos TEST contaminantes de miu-portable-registry, miu-portable-skills y miu-public-data; regla CI que impida TEST/HUESO/DATO en rutas productivas. |
| `tests/fixtures/README.md` | 321 B | Párrafo de prosa: auditar y retirar archivos TEST contaminantes; conservar casos útiles bajo `tests/fixtures/`; prueba CI que impida publicar fixtures como HUESO/DATO/SKILL canónico. |

## Lo que NO hay (SÉ, por listado de raíz y subdirectorios)

- No hay `src/`, no hay `skills/`, no hay código de ninguna skill.
- No hay `requirements.txt`, no hay `docs/`, no hay `examples/`.
- No hay tests ejecutables: `tests/` contiene solo `fixtures/README.md`.
- No hay licencia.
- No hay archivos de datos (CSV/JSON) en el repo.

## NO SÉ

- **Qué era el pushed_at de noviembre de 2026** que el censo SUELOS_FERTILES.md §5.1 atribuyó a este repo. El HEAD de main es 2026-07-10; la historia de main no explica un push de noviembre. No se verificaron otras ramas.
- **A qué apunta el SHA256** del stub `SKILL_Test Enrutamiento Otro Skill.md` (d8a8805c…). El archivo no nombra su objetivo.
- **Cuáles son "las 5 skills afectadas"** de `config/models.yml`. No hay skills en el repo.
- **Si el workflow de rechazo de contaminación llegó a ejecutarse alguna vez.** El archivo no es un workflow válido; no se leyeron runs.
