---
name: mapa-orgaos-e-competencia
description: >
  Para onde vai a peça. A chave TCU × TCE é a ORIGEM DA VERBA, não o ente (TV7): verba federal
  repassada = TCU; verba própria estadual/municipal = TCE. Roteia também para o MP (improbidade,
  notícia-crime), a Câmara Municipal (infração político-administrativa de prefeito, DL 201) e a CGU
  (recurso de LAI negada no Executivo Federal, Lei 12.527 art. 16). Base literal: CF 74 §2º e 31; a
  extensão aos TCEs (art. 75) e a origem-da-verba (art. 70 p.ú.) vêm ancoradas em TV7/TV9. Alerta a
  EC 139/2026 no art. 31 §1º. Aciona: quando o usuário pergunta "para quem eu mando isso", "é TCU ou
  TCE?", "quem julga o prefeito?", ou quando o master precisa rotear um vício com lastro ao órgão certo.
---

# Mapa de órgãos e competência — para onde a peça vai

Rotear errado **queima prazo e credibilidade**. Esta skill decide o **destino** da peça. A pergunta
que abre tudo não é "de qual ente é o dinheiro" — é **"de onde veio a verba"** (TV7).

## Quando esta skill entra

- O usuário pergunta "para quem eu mando", "é TCU ou TCE?", "quem julga o prefeito?".
- O `opositor-master` tem um vício com lastro e precisa do **órgão** antes de escolher o gerador de peça.
- Sempre que houver **dinheiro público envolvido** — para aplicar a chave da origem da verba.

## A chave-mestra: a ORIGEM DA VERBA (TV7)

A competência do Tribunal de Contas segue **a origem do recurso**, não o nível do ente que gastou —
ancorada em **CF art. 70, parágrafo único + art. 74 §2º** (TV7, `travas-defasagem.md`):

| Origem da verba | Órgão | Por quê |
|---|---|---|
| **Federal repassada** (convênio, transferência voluntária da União, recurso do SUS/FNDE etc.) a Estado ou Município | **TCU** | Quem usa verba **federal** presta contas ao controle **federal** |
| **Própria** do Estado ou do Município (arrecadação, orçamento local) | **TCE** (ou TCM onde houver) | A verba nasceu no ente → controle **estadual/municipal** |

> Um mesmo prefeito pode responder ao **TCU** por um convênio federal e ao **TCE** pela folha municipal —
> no mesmo mês. A pergunta que resolve é sempre **"de onde saiu esse dinheiro?"**.

**Legitimidade para denunciar ao TC:** "Qualquer cidadão, partido político, associação ou sindicato é
parte legítima para... denunciar irregularidades ou ilegalidades perante o Tribunal de Contas da União"
(CF art. 74 §2º). A regra **estende-se aos TCEs** (CF art. 75, "no que couber" — via TV9).

## Os outros destinos

| Órgão | Quando | Base | Legitimado / prova |
|---|---|---|---|
| **MP** (Ministério Público) | Improbidade e notícia-crime | Lei 8.429 art. 14 (representação) + art. 22 (MP instaura inquérito civil mediante essa representação) | Qualquer pessoa |
| **Câmara Municipal** | **Infração político-administrativa** de prefeito (cassação de mandato) | DL 201 art. 5º (rito) — denúncia por **qualquer eleitor** (art. 5º, I); afastamento por **2/3** dos vereadores | Qualquer eleitor |
| **CGU** | Recurso de **LAI negada** no **Executivo Federal** | Lei 12.527 art. 16 | O próprio requerente, em 2ª instância |
| **Câmara + TCE** | Contas anuais do prefeito | CF art. 31: controle externo da Câmara **com auxílio** do TCE (§1º); parecer prévio só cai por 2/3 (§2º); **60 dias** à disposição do contribuinte (§3º) | Contribuinte (exame) |

## DL 201 — a distinção que não pode escorregar

- **Art. 1º — crimes de responsabilidade** ("apropriar-se de bens ou rendas públicas...", "desviar rendas
  ou verbas...", etc.): sujeitos ao **Poder Judiciário**, **independentemente** do pronunciamento da Câmara.
- **Art. 4º/5º — infrações político-administrativas**: julgadas pela **Câmara**, com cassação de mandato.
  A **denúncia é de qualquer eleitor** (art. 5º, I).

Roteiam para lugares diferentes — Judiciário/MP num caso, Câmara no outro. O opositor gera a **denúncia
à Câmara** (leigo protocola); a persecução penal do art. 1º é **notícia-crime ao MP**.

## Alerta de vigência — EC 139/2026 (TV1)

O **art. 31 §1º** está na **redação nova da EC 139/2026**: o controle externo da Câmara é exercido com o
auxílio dos Tribunais de Contas dos Estados/Município, **"vedada sua extinção, criação ou instalação"**.
Emenda **posterior ao corte de treino** dos modelos — **citar a redação antiga é erro**. O §4º mantém
vedada a **criação** de Tribunais/Conselhos de Contas **municipais**.

## Travas / limites

- **Nada sem lastro no `context/`** — órgão, competência ou prazo fora dos anexos vira `[FALTA LASTRO]`.
- **Prazo de rito de TCE varia por UF** (regimento próprio, CF art. 75 "no que couber") → **não hardcodar**;
  marca `[VERIFICAR PRAZO]` por UF (TV9). **Nunca fabricar prazo** (P7).
- CF art. 70 p.ú. e art. 75 estão **verbatim** em `context/cf-ancoras-fiscalizador.md` (captura 18/08); a
  regra de origem-da-verba e a extensão ao TCE também têm âncora em **TV7/TV9** (`travas-defasagem.md`).
- **Contencioso pleno** de licitação/TCU → `licitacoes-adv-os`; **ação popular / MS** → `civel-adv-os`;
  **peça eleitoral** → `eleitoral-adv-os`. O opositor **aponta, nunca duplica**.
- **Apartidável:** roteia o **ato**, não o lado.
