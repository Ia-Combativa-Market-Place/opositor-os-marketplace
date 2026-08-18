---
name: mapa-legitimados
description: >
  Quem pode usar o quê. A legitimidade NÃO é toda "qualquer pessoa" — e a diferença decide se a
  peça é aceita ou barrada na porta. Mapeia cinco categorias com base literal: CIDADÃO-ELEITOR
  (ação popular, prova = título eleitoral, Lei 4.717 art. 1º §3º) × QUALQUER PESSOA (LAI, improbidade,
  impugnação de edital) × QUALQUER CONTRIBUINTE (contas do município nos 60 dias, CF 31 §3º) ×
  QUALQUER ELEITOR (denúncia à Câmara, DL 201 art. 5º I) × CIDADÃO/PARTIDO/ASSOCIAÇÃO/SINDICATO
  (denúncia ao TCU, CF 74 §2º). Diz a prova documental de cada uma. Aciona: quando o usuário
  pergunta "eu posso fazer isso?", "preciso ser eleitor/morador/contribuinte?", "associação pode
  denunciar?", ou quando o master precisa confirmar a legitimidade antes de gerar a peça.
---

# Mapa de legitimados — quem pode usar o quê

O erro que barra a peça na porta é presumir que **tudo é "qualquer pessoa"**. Não é. A ação popular
pede **cidadão-eleitor**; as contas do município, **contribuinte**; a denúncia à Câmara, **eleitor**.
Errar a categoria queima o instrumento. Esta skill fixa **quem pode**, com a **prova** de cada um.

## Quando esta skill entra

- O usuário pergunta se **ele** pode agir ("sou de outra cidade", "não voto aqui", "somos uma
  associação", "sou PJ / estrangeiro").
- O `opositor-master` precisa confirmar a legitimidade **antes** de casar o instrumento à peça.
- Sempre que o instrumento escolhido for **ação popular** — a categoria mais estreita (TV6).

## As cinco categorias (base verbatim no `context/`)

| Categoria | Instrumento(s) | Base legal | Prova documental |
|---|---|---|---|
| **Qualquer pessoa / a todos** | Petição e certidão · Pedido LAI · Representação por improbidade · Impugnação de edital | CF 5º XXXIV ("a todos assegurados"); Lei 12.527 art. 10 ("qualquer interessado"); Lei 8.429 art. 14 ("qualquer pessoa"); Lei 14.133 art. 164 ("qualquer pessoa") | Só identificação do requerente — **inclui PJ e não-eleitor** |
| **Cidadão-eleitor** | Ação popular | Lei 4.717 art. 1º + **§3º** | **Título eleitoral** (ou documento que a ele corresponda) |
| **Qualquer contribuinte** | Exame das contas do Município | CF art. 31 §3º | Condição de contribuinte do Município |
| **Qualquer eleitor** | Denúncia à Câmara (infração político-administrativa de prefeito) | DL 201/1967, art. 5º, I | Inscrição eleitoral |
| **Cidadão, partido, associação ou sindicato** | Denúncia ao TCU/TCE | CF art. 74 §2º | Cidadão: título; associação/sindicato: ato constitutivo/estatuto |

## O que cada base diz, na letra

- **LAI — qualquer interessado, sem motivar.** "Qualquer interessado poderá apresentar pedido de acesso"
  (art. 10); "são vedadas quaisquer exigências relativas aos motivos determinantes da solicitação"
  (art. 10 §3º). A mais ampla e a mais barata das portas.
- **Improbidade — qualquer pessoa.** "Qualquer pessoa poderá representar à autoridade administrativa
  competente para que seja instaurada investigação..." (art. 14). Escrita, assinada, com qualificação,
  fatos, autoria e provas (art. 14 §1º).
- **Impugnação de edital — qualquer pessoa.** "Qualquer pessoa é parte legítima para impugnar edital de
  licitação por irregularidade..." (Lei 14.133 art. 164).
- **Ação popular — cidadão, provado pelo título.** "Qualquer cidadão será parte legítima para pleitear a
  anulação ou a declaração de nulidade de atos lesivos ao patrimônio..." (art. 1º); "a prova da cidadania,
  para ingresso em juízo, será feita com o título eleitoral, ou com documento que a ele corresponda"
  (art. 1º §3º). Prescreve em **5 anos** (art. 21).
- **Contas do Município — qualquer contribuinte, 60 dias.** "As contas dos Municípios ficarão, durante
  sessenta dias, anualmente, à disposição de qualquer contribuinte, para exame e apreciação, o qual
  poderá questionar-lhes a legitimidade, nos termos da lei" (CF art. 31 §3º).
- **Denúncia à Câmara — qualquer eleitor.** "A denúncia escrita da infração poderá ser feita por qualquer
  eleitor, com a exposição dos fatos e a indicação das provas" (DL 201 art. 5º, I).
- **Denúncia ao TCU — cidadão, partido, associação ou sindicato.** "Qualquer cidadão, partido político,
  associação ou sindicato é parte legítima para, na forma da lei, denunciar irregularidades ou
  ilegalidades perante o Tribunal de Contas da União" (CF art. 74 §2º).

## A diferença que salva a peça

- **Ação popular é a armadilha (TV6):** exige **título eleitoral**. Quem não vota naquela unidade, PJ e
  estrangeiro **não têm legitimidade** — a via deles é LAI, improbidade ou impugnação de edital ("qualquer
  pessoa"), ou a denúncia ao TCU/TCE via **associação/sindicato**.
- **"Contribuinte" ≠ "eleitor" ≠ "cidadão".** As contas do Município abrem-se ao **contribuinte** (CF 31
  §3º); a denúncia à Câmara é do **eleitor** (DL 201 art. 5º I). São chaves distintas — não misturar.
- **Associação e sindicato** só aparecem nomeados na denúncia ao **Tribunal de Contas** (CF 74 §2º). Para
  litigar em juízo (ação civil pública, MS coletivo) → advogado e `civel-adv-os`.

## Travas / limites

- **Nada sem lastro no `context/`** — categoria, prova ou prazo fora dos anexos vira `[FALTA LASTRO]`.
- **Legitimidade confirmada ≠ mérito.** Poder protocolar não é ter razão: a peça segue como **pedido de
  apuração** (P2), nunca afirmação de culpa; o aviso de risco (Lei 8.429 art. 19 / CP 339) é mostrado
  antes de gerar (P3), pela skill `aviso-cp339-art19-e-ce326a`.
- **Apartidável:** a categoria vale para qualquer cidadão, de qualquer partido, contra qualquer gestão.
- **Prazos de rito (TCE) por UF** não são hardcodados → `[VERIFICAR PRAZO]` (TV9). **Nunca fabricar prazo** (P7).
