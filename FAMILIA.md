# FAMILIA — miu-portable-skills

Fecha de lectura: 2026-11-09. Relaciones verificadas en los archivos del repo (main, HEAD 7b2213a6) y en el censo SUELOS_FERTILES.md.

## Familia inmediata: la línea miu-portable

| Repo | Relación (SÉ) |
|---|---|
| **miu-portable-registry** | Citado en la AUDITORIA como sede de la base bibliográfica (`docs/bibliografia/`, GitHub público). Citado en el workflow de rechazo de contaminación junto a este repo y miu-public-data. Minado en la tanda 3 de Veta (2026-11-09): biblioteca de citas, no un registro; 42 archivos, 152.460 B; 37 CSV, 275 filas. La auditoría dice ~107 citas; el registry minado tiene 275 filas en CSV — los conteos no coinciden (ver NO SÉ). |
| **miu-portable** | Minado en la tanda 1 de Veta (2026-11-08): muerto 2026-08-23. El README de este repo lo nombra como parte del mismo ecosistema portable. |
| **miu-portable-extra** | Minado en la ola 1 de Veta (2026-11-07). |
| **miu-public-data** | Minado en la tanda 2 de Veta (2026-11-09): muerto 2026-07-10, cero datasets. Citado en el workflow de rechazo de contaminación junto a este repo y miu-portable-registry. |
| **miu-portable-private** | Privado. Citado en el censo como uno de los 7 privados, acceso no verificado. No se leyó. |

## Relaciones que el repo declara

| Destino | Qué dice el repo |
|---|---|
| **miu-agents** | El README dice que este módulo "proporciona habilidades base que los agentes IA pueden consumir". miu-agents existe (minería ola 4, en curso) y su último commit es 2026-08-25. |
| **FranBot** | El README dice que las skills estarían "disponibles para comandos y procesamiento de Telegram". FranBot es repo vivo (excluido de minería). |
| **MIU / IFT** | El README declara "Alineación con IFT (Información Fluctuation Theory)" sin desarrollar. La AUDITORIA rechaza MIU_V12.0 (DOI 10.5281/zenodo.20547558). |
| **miu-ecosistema** | La AUDITORIA cita "miu-ecosistema (Drive)" como fuente canónica. Es el repo puerta (vivo, excluido de minería). |

## Relaciones por tema (SÉ)

- **Cuarentena de test:** el workflow y el README de fixtures nombran tres repos con el mismo problema de contaminación: miu-portable-registry, miu-portable-skills y miu-public-data. Los tres están minados por Veta (registry tanda 3, skills ola 4, public-data tanda 2).
- **Metodología NEXO:** el NEXO_GENERICO v1.1 es la versión portable y sin dominio del protocolo que otras voces del ecosistema usan (Ω0–Ω6, K_τ, 4 estados de evidencia). Su origen declarado: sintetizado de 4 documentos NEXO previos (DEVELOPER v2.1, v3.0, v3.2) + RIGOR_EPISTEMICO_v2.
- **La familia miu-portable como vertido:** los cuatro repos minados de esta línea (miu-portable, miu-portable-extra, miu-portable-registry, miu-public-data) y este comparten el patrón de julio–agosto de 2026: documentos y andamios sin implementación completa.

## NO SÉ

- **Si las ~107 citas de la auditoría y las 275 filas del registry minado hablan de lo mismo.** Los conteos difieren (107 vs 275) y las fechas difieren (auditoría 2026-07-04, registry minado 2026-11-09). No se cruzaron fila a fila.
- **Si FranBot o miu-agents llegaron a consumir alguna skill de este repo.** No hay código que consumir y no hay evidencia de consumo en este repo.
- **Qué era el pushed_at de noviembre de 2026** del censo. Main termina el 10 de julio.
