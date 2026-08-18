---
name: consolidador-dossie
description: >
  Empacota um ou vários achados num dossiê estruturado — cada achado com o ato publicado, a
  fonte exata (diário, data, página/seção), a norma violada (artigo/inciso) e a peça
  sugerida com o órgão de destino. É o entregável do jornalista e do pré-candidato (que
  publicam ou montam o caso, não protocolam) e o "dossiê pronto para o advogado" na fase
  judicial — ação popular, mandado de segurança e reclamação constitucional por SV 13, que
  exigem OAB. O dossiê organiza e roteia; NÃO substitui o advogado no protocolo judicial nem
  redige a peça de contencioso (isso é civel-adv-os). Mantém a postura de apuração: cada
  achado é uma suspeita documentada para verificação, nunca uma culpa afirmada. Aciona:
  quando o usuário quer "montar um dossiê", "consolidar os achados", "material para o
  advogado", "juntar tudo num relatório", "caso contra a gestão" ou preparar ação
  popular/MS.
---

# Consolidador de dossiê

## Quando esta skill entra

Quando os achados precisam virar **um pacote**, não uma peça avulsa:

- O **jornalista** quer o material organizado para escrever a matéria (a "peça" dele é a
  reportagem, não a representação).
- O **pré-candidato** monta o caso consolidado contra a gestão.
- O vício exige **via judicial** — **ação popular** (Lei 4.717), **mandado de segurança** ou
  **reclamação por SV 13** — que o leigo **não** protocola sozinho. Aqui o produto entrega o
  **dossiê pronto para o advogado** e roteia a `civel-adv-os`, sem redigir a peça judicial.

## O que o dossiê contém (um bloco por achado)

Cada achado é uma ficha fechada e verificável:

1. **Achado** — o que foi encontrado, em uma frase factual e sem adjetivar intenção.
2. **Fonte** — **diário/veículo, data, página/seção e URL** do ato publicado (P5). Sem a
   fonte exata, o achado **não entra** no dossiê — devolve `[FALTA LASTRO]`.
3. **Norma violada** — artigo e inciso, citados **só do `context/`**. Onde a base não está no
   corpus, marca `[VERIFICAR]` em vez de inventar.
4. **Peça sugerida e órgão** — a saída do `roteador-vicio-orgao`: representação (TCE/TCU/MP),
   denúncia à Câmara, impugnação de edital, pedido LAI, ou **"via judicial → advogado"**.
5. **Prazo** — o prazo crítico do roteamento (ex.: impugnação de edital = 3 dias úteis antes
   da abertura; ação popular = 5 anos, Lei 4.717 art. 21). Onde não fechado, `[VERIFICAR
   PRAZO]` (P7).
6. **Status do lastro** — completo / parcial / `[FALTA LASTRO]`, para o leitor saber o que
   ainda precisa de prova (ex.: um pedido LAI pendente).

## O corte judicial (o que o dossiê NÃO faz)

| Instrumento | O dossiê faz | Não faz |
|---|---|---|
| Ação popular (Lei 4.717 — legitimado é o **cidadão-eleitor**, prova pelo título eleitoral, art. 1º §3º) | Consolida achado + fonte + norma e roteia a `civel-adv-os` | Redigir/protocolar a petição inicial (exige advogado — TV6) |
| Mandado de segurança | Empacota o dossiê | Redigir o MS (peça de advogado; prazo `[VERIFICAR PRAZO]`, fora do escopo leigo → `civel-adv-os`) |
| Reclamação constitucional por SV 13 (nepotismo) | Empacota + sugere representação administrativa como via de leigo | Reclamação ao STF (técnica, exige advogado — TV8) |

O dossiê é o **hand-off**: entrega ao advogado tudo pronto para ele decidir e redigir. Não
finge ser a peça judicial.

## Formato de saída

Um documento único, legível por leigo, com: capa (alvo, esfera, relógio A/B), sumário dos
achados, uma ficha por achado (blocos acima) e uma seção final de **próximos passos** —
quais peças o próprio usuário protocola (com link para o gerador correspondente) e o que vai
para o advogado. Cada peça de fiscalização que sair do dossiê passa, ao ser gerada, pelo
`aviso-cp339-art19-e-ce326a` (P3) e pelo `guard-para-apuracao` (P2).

## Postura no dossiê inteiro (P2 aplicado ao conjunto)

O dossiê é um **conjunto de suspeitas documentadas para apuração**, não um libelo. O título e
a linguagem evitam "provas de que o gestor desviou"; usam "achados que requerem apuração".
**Antes de consolidar um dossiê que vai ser publicado** (jornalista/pré-candidato, não só protocolado),
roda o `aviso-cp339-art19-e-ce326a` (P3): confirmação de que os fatos são verdadeiros e o usuário assume
a responsabilidade — publicar sabendo da inocência é crime (CP 339; na janela eleitoral, CE 326-A §3º).
Isso protege o usuário — um dossiê publicado que **afirma** culpa de quem se sabe inocente
expõe ao CP 339 e, na janela eleitoral com alvo candidato, ao CE 326-A e seu §3º (que atinge
**quem divulga/propala**, não só quem redige — ver `freios-penais.md`). Se algum gatilho
eleitoral está ativo, o `disclaimer-eleitoral` (P6) entra antes da consolidação/publicação.

## Travas / limites

- **Sem fonte exata, o achado não entra** (P1/P5): diário + data + página + URL, senão
  `[FALTA LASTRO]`.
- **Norma só do `context/`**; fora do corpus → `[VERIFICAR]`. Prazo não fechado → `[VERIFICAR
  PRAZO]` (P7).
- **Postura de apuração no dossiê inteiro** (P2) — inclui a divulgação (CE 326-A §3º na janela
  eleitoral, P6).
- **Só ato de autoridade** (P4): não consolida perseguição a servidor de carreira por rotina.
- **Ação popular/MS/reclamação = hand-off ao advogado** (TV6/TV8), nunca peça judicial pronta
  → `civel-adv-os`. Peças de leigo que saírem do dossiê passam pelo aviso P3 ao serem geradas.
