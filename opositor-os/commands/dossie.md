---
description: Consolida o dossiê: achado + fonte + norma + peça, pronto para protocolar ou entregar ao advogado.
---

# /dossie

Empacota o caso num **dossiê** — cada achado com sua fonte (diário + data + página), a norma violada e
a peça cabível. É o entregável do jornalista e do pré-candidato, e o **dossiê pronto para o advogado**
quando o caso migra para a fase judicial (ação popular, mandado de segurança → `civel-adv-os`).

**Skill a acionar:** `consolidador-dossie`

Um achado sem lastro documental não entra no dossiê — vira `[FALTA LASTRO]`. Prazo que a pesquisa não
fechou (rito de TCE por UF, reclamação por SV 13) entra como `[VERIFICAR PRAZO]`, nunca inventado.

Antes de consolidar (obrigatório quando o dossiê vai ser publicado): `aviso-cp339-art19-e-ce326a`
(confirmação de veracidade, P3) e, se houver gatilho eleitoral, `disclaimer-eleitoral`.

Feche por `validador-opositor-vigente` e `suprema-corte-opositor`. Nenhuma citação sem âncora em `context/`.
