# HISTORIAL — miu-portable-skills

Fuente: `list_commits`, rama main, 2026-11-09. Total: **17 commits**.
Rango: 2026-07-03T21:02:12Z → 2026-07-10T18:38:49Z. **Toda la actividad ocurre en 7 días.**
Último commit: 7b2213a6, 2026-07-10T18:38:49Z. Muerto desde entonces (4 meses a la lectura).

## Cronología completa

| # | Fecha (UTC) | SHA | Mensaje |
|---|---|---|---|
| 1 | 2026-07-03 21:02:12 | 273cb0ac | Registro MIU: SKILL - Test Enrutamiento Otro Skill |
| 2 | 2026-07-04 20:39:48 | 7e7c4b8e | Add files via upload |
| 3 | 2026-07-04 22:18:44 | 6a0db089 | Actualización |
| 4 | 2026-07-04 22:19:26 | ef8525a0 | Nexo generico |
| 5 | 2026-07-10 05:29:22 | 9cb58955 | docs: add README (auto-generado por Auditor de Integridad MIU) |
| 6 | 2026-07-10 14:26:30 | 24fdcf17 | fix: centralize current LLM models and remove deprecated aliases |
| 7 | 2026-07-10 14:26:31 | 8424f501 | chore: quarantine test fixtures and block corpus contamination |
| 8 | 2026-07-10 15:58:35 | 1f482053 | fix(models): centralize provider registry and migrate retired aliases |
| 9 | 2026-07-10 15:58:36 | 10013d26 | chore: quarantine test fixtures and block corpus contamination |
| 10 | 2026-07-10 16:51:12 | 26fc14e8 | fix(skills): centralize providers and replace deprecated model IDs |
| 11 | 2026-07-10 16:51:13 | c8a9ed27 | chore(test): quarantine fixtures and remove production test artifacts |
| 12 | 2026-07-10 17:35:07 | 4da2d0ce | fix(skills): migrate deprecated models and centralize provider fallback |
| 13 | 2026-07-10 17:35:08 | 01d95f7b | chore(tests): quarantine routing fixtures and block test contamination |
| 14 | 2026-07-10 17:52:09 | 90546f83 | centralize model routing and migrate deprecated providers |
| 15 | 2026-07-10 17:52:10 | 28541fc6 | quarantine test artifacts from production registries |
| 16 | 2026-07-10 18:38:48 | 2df1a05e | fix(skills): centralize model registry, health checks and provider failover |
| 17 | 2026-07-10 18:38:49 | 7b2213a6 | chore: quarantine test artifacts and prevent canonical ingestion |

## Patrón (SÉ)

- **Tres fases.** (1) 3 jul: primer registro SKILL. (2) 4 jul: subida de los documentos de registros (auditoría, nexo, metodología) + "Actualización". (3) 10 jul: README auto-generado y 12 commits en 5 horas.
- **Pares fix + chore.** El 10 de julio los commits vienen en pares con 1 segundo de diferencia: un `fix` (centralizar modelos, migrar retirados) seguido de un `chore` (cuarentena de fixtures de test). Son 6 pares (commits 6–17). El trabajo del día fue doble: migrar modelos retirados (Groq/DeepSeek) y sacar artefactos de test de las rutas productivas.
- **El README llega tarde y vacío.** El README (commit 5, 05:29Z del 10 jul) se genera después de los documentos y antes de la jornada de migración/cuarentena. Es un esquema con placeholders, no una descripción del contenido real.
- **Ningún commit añade código.** Los 17 commits son: 1 registro SKILL, subida de documentos, README, y migración/cuarentena de configuración. No hay ningún commit de implementación de skills.

## NO SÉ

- **Qué cambió en los commits "Actualización" (6a0db089) y "Add files via upload" (7e7c4b8e).** Los mensajes no describen el contenido; no se leyó el diff por archivo.
- **Qué era el pushed_at de noviembre de 2026** del censo SUELOS_FERTILES.md §5.1. No hay commits en main después del 10 de julio. No se verificaron otras ramas ni tags.
