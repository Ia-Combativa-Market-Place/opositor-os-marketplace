---
description: Abre a fiscalização. O master identifica quem você é, qual esfera e qual relógio, e leva o caso adiante.
---

# /opositor

Fiscalização de ato público — **qualquer cidadão, de qualquer partido, contra qualquer gestão**.
Aqui se fiscaliza o **ato**, nunca o lado.

**Skill a acionar:** `opositor-master`

O master faz a triagem em três eixos — **quem você é** (vereador de oposição, pré-candidato,
jornalista, associação, sindicato, cidadão) × **qual esfera** (municipal / estadual / federal) ×
**qual relógio** (A eleitoral, eleições gerais out/2026 · B evergreen, fiscalização municipal do
mandato inteiro).

Aplica o **corte leigo × advogado**: entrega pronta a peça que você protocola sozinho (LAI,
representação a TCE/TCU/MP, denúncia à Câmara, impugnação de edital) e **empacota dossiê + roteia**
o que exige advogado (ação popular, mandado de segurança → `civel-adv-os`). Todo vício passa pelo
`roteador-vicio-orgao`; as travas de postura de C4 ficam carregadas do início.

Antes de entregar qualquer peça, feche por `validador-opositor-vigente` e `suprema-corte-opositor`.
Sem ato publicado (URL/data) + norma violada (artigo/inciso), devolve `[FALTA LASTRO]` — nunca inventa.
