---
description: Denúncia de infração político-administrativa de prefeito à Câmara (DL 201, art. 5º) — por qualquer eleitor.
---

# /denuncia-camara

Monta a denúncia por **infração político-administrativa** de prefeito, protocolada na Câmara
Municipal. Legitimidade: **qualquer eleitor** do município (DL 201/1967, art. 5º) — sem OAB.

**Antes de gerar (obrigatório):**
- `aviso-cp339-art19-e-ce326a` — texto e pena do risco penal, com confirmação de veracidade.
- `guard-para-apuracao` — pedido de apuração, nunca imputação de crime.

**Skill que gera:** `gerador-denuncia-camara`

Só ato de **autoridade** (quem decide, nomeia, contrata ou autoriza) — a trava
`guard-servidor-de-carreira` barra transformar a denúncia em perseguição a concursado por rotina.
Sem ato publicado + norma violada, `[FALTA LASTRO]`.

Feche por `validador-opositor-vigente` e `suprema-corte-opositor`. Nenhuma citação sem âncora em `context/`.
