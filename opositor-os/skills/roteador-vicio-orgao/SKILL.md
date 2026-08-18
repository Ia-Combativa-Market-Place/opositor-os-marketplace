---
name: roteador-vicio-orgao
description: >
  Motor de roteamento do opositor-os. Recebe um vício já lastreado (ato publicado com
  URL/data + norma violada) e devolve o órgão certo, a peça certa e o prazo crítico,
  aplicando a tabela vício → órgão → peça → prazo. A chave TCU × TCE é a ORIGEM DA VERBA
  (verba federal repassada = TCU; verba própria estadual/municipal = TCE), nunca o ente.
  Alerta que só a impugnação de edital tem prazo FATAL e curto (3 dias úteis antes da
  abertura); os demais correm por anos (prescrição). Faz o corte leigo × advogado: o que
  o leigo protocola sozinho vira peça pronta; ação popular e mandado de segurança viram
  dossiê roteado ao civel-adv-os. É o coração do produto — o fosso é o roteamento, não a
  varredura. Aciona: quando o usuário tem um achado ou vício e pergunta "onde eu denuncio
  isso", "qual órgão recebe", "que peça eu faço", "para quem eu levo" ou "qual o prazo".
---

# Roteador vício → órgão → peça → prazo

## Quando esta skill entra

Depois que a varredura (C2) ou o próprio usuário trouxe um **vício com lastro**: o ato
publicado (com URL/data do diário) mais a norma que ele violou. Sem os dois, esta skill
não roteia — devolve `[FALTA LASTRO]` e volta ao `dever-de-lastro-documental` (P1). O
roteamento é o produto; a decisão de *para onde* e *que peça* é o que nenhuma ferramenta
gratuita entrega.

## A chave que decide tudo: TCU × TCE = origem da verba

Não é o ente que define o tribunal de contas — é **de onde saiu o dinheiro** (CF art. 70,
parágrafo único + art. 74 §2º, per TV7 de `travas-defasagem.md`):

- **Verba FEDERAL repassada** a município/estado (convênio, transferência voluntária, SUS,
  FUNDEB federal…) → **TCU**. O art. 74 §2º nomeia os legitimados: *"Qualquer cidadão,
  partido político, associação ou sindicato é parte legítima para… denunciar
  irregularidades ou ilegalidades perante o Tribunal de Contas da União"*.
- **Verba PRÓPRIA** estadual ou municipal → **TCE** (ou TCM onde houver; extensão pela
  CF art. 75, "no que couber" — TV9).
- **Na dúvida sobre a origem**, o pedido LAI (`gerador-pedido-lai`) é o passo anterior:
  pergunta a fonte da verba antes de escolher o tribunal. Rotear ao órgão errado queima
  prazo e credibilidade (armadilha #4 da pesquisa).

## Tabela de roteamento

| Vício (com lastro) | Órgão(s) | Peça → skill | Prazo crítico |
|---|---|---|---|
| Dispensa/inexigibilidade fora de hipótese | TCE **ou** TCU (origem da verba) + MP se houver indício de dano ao erário (L8429 art. 10) | Representação → `gerador-representacao` | Sem prazo fatal; quanto mais recente, mais fácil apurar |
| Edital com cláusula restritiva | Comissão/agente de contratação (impugnação administrativa, L14.133 art. 164); só depois, se recusada, TCE | Impugnação → `gerador-impugnacao-edital` | **FATAL: até 3 dias úteis ANTES da abertura** |
| Aditivo acima do limite | TCE | Representação → `gerador-representacao` | Sem prazo fatal; ver prescrição L8429 art. 23 |
| Nomeação sem concurso | MP + TCE (+ ação popular se já lesivo) | Representação + dossiê | Ação popular: 5 anos (L4.717 art. 21) |
| Nepotismo (SV 13) | MP — representação administrativa | Representação → `gerador-representacao` | Sem prazo fatal (TV8: reclamação ao STF é de advogado, não de leigo) |
| Diária/verba atípica | LAI primeiro; se confirma, TCE | LAI → `gerador-pedido-lai` → Representação | LAI: 20 + 10 dias (L12.527 art. 11) |
| Estouro de gasto com pessoal (LRF) | TCE + Câmara | Representação + pedido à Câmara | `[VERIFICAR PRAZO]` de recondução por UF |
| Ausência/atraso de RREO ou RGF | TCE + MP | Representação → `gerador-representacao` | — |
| Crime de responsabilidade do prefeito (DL 201 art. 1º) | Ministério Público (ação penal pública) | Notícia-crime → `gerador-representacao`/dossiê | Prescrição penal pela pena máxima do inciso |
| Infração político-administrativa do prefeito (DL 201 arts. 4º-5º) | Câmara Municipal | Denúncia → `gerador-denuncia-camara` | Processo conclui em **90 dias** (art. 5º VII) |
| Recusa/silêncio a pedido LAI | Autoridade superior → CGU (federal) ou controle equivalente | Recurso → `gerador-pedido-lai` | **10 dias** para recorrer (L12.527 art. 15) |
| Ato lesivo já consumado, patrimônio afetado | Judiciário (vara da Fazenda) | **Ação popular = dossiê** → `civel-adv-os` | 5 anos (L4.717 art. 21) |

## O corte leigo × advogado (o master aplica)

O `jus postulandi` **não** alcança a ação judicial comum. Este produto:

- **Gera a peça pronta** para o que o leigo protocola sozinho (legitimidade universal, sem
  OAB): pedido LAI, representação a TCE/TCU/MP, denúncia à Câmara (DL 201 art. 5º I, "por
  qualquer eleitor"), impugnação administrativa de edital (art. 164), notícia-crime,
  representação por improbidade (L8429 art. 14, "qualquer pessoa").
- **Gera só o dossiê e roteia** o que exige advogado: **ação popular** (L4.717 — legitimado
  é o cidadão-eleitor, prova pelo título eleitoral, art. 1º §3º), **mandado de segurança**,
  **reclamação constitucional** por SV 13 → empacota via `consolidador-dossie` e aponta
  para `civel-adv-os`. Nunca promete protocolar em juízo pelo usuário.

## Depois de rotear

Toda peça de geração passa **antes** pelo `aviso-cp339-art19-e-ce326a` (P3) e pelo
`guard-para-apuracao` (P2 — pedido de apuração, nunca afirmação de culpa). Se o alvo é
candidato/pré-candidato 2026 ou estamos na janela eleitoral, o `disclaimer-eleitoral`
(P6) dispara antes de gerar/publicar.

## Travas / limites

- **Não roteia sem lastro** (P1): ato publicado + norma violada, senão `[FALTA LASTRO]`.
- **TCU × TCE pela origem da verba, nunca pelo ente** (TV7). Na dúvida, LAI antes.
- **Só a impugnação de edital tem prazo fatal e curto** (3 dias úteis); avisar de imediato.
  Onde a fonte não fechou o prazo (rito de TCE por UF, LRF), marca `[VERIFICAR PRAZO]` — não
  inventa (P7 / TV9).
- **Ação popular, MS e reclamação por SV 13 = dossiê + `civel-adv-os`**, nunca "peça pronta
  de leigo" (TV6, TV8).
- **Nunca redige peça eleitoral** — se a conversa migra para propaganda/AIJE/AIME/RCED, para
  e roteia a `eleitoral-adv-os` (ver `eleitoral-fronteira.md`).
- Cita só o que tem lastro em `context/`. Base ausente do corpus → `[VERIFICAR]`.
