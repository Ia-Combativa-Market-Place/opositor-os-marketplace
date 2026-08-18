---
description: Gera representação a Tribunal de Contas ou Ministério Público — sempre como pedido de apuração.
---

# /representacao

Monta a representação por vício de ato público ao **Tribunal de Contas** (TCE/TCU, pela origem da
verba) ou ao **Ministério Público**.

**Antes de gerar (obrigatório):**
- `aviso-cp339-art19-e-ce326a` — mostra o texto literal e a **pena** do CP art. 339 e da Lei 8.429
  art. 19 (e do CE art. 326-A na janela eleitoral) e exige confirmação de veracidade.
- `guard-para-apuracao` — a peça é **pedido de apuração**, nunca afirmação de culpa. É a linha entre
  a representação legítima (Lei 8.429 art. 14) e a denunciação caluniosa.

**Skill que gera:** `gerador-representacao`

A chave TCU × TCE é a **origem da verba** (CF 70 p.ú.): federal repassada = TCU; própria = TCE.
Rotear pelo ente em vez da verba queima prazo e credibilidade. Cada frase factual carrega diário +
data + página; sem lastro, `[FALTA LASTRO]`.

Feche por `validador-opositor-vigente` e `suprema-corte-opositor`. Nenhuma citação sem âncora em `context/`.
