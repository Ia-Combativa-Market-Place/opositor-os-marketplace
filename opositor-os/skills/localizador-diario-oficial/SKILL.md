---
name: localizador-diario-oficial
description: >-
  Resolve ONDE o diário oficial do ente-alvo vive antes de tentar ler qualquer coisa — camada de
  suporte C2 do opositor-os (o produto é o roteamento, não a varredura; a varredura tem substituto
  grátis). Município publica em (a) diário próprio (capitais), (b) Diário Oficial dos Municípios de
  associação estadual, (c) empresa privada de imprensa oficial, ou (d) — pior caso — PDF solto ou
  mural físico. Estado = DOE por UF; União = DOU (imprensanacional.gov.br). Declara cobertura PARCIAL
  honesta, nunca promete "todo diário oficial do Brasil"; aponta o Querido Diário (agregador aberto,
  350+ municípios, API pública) como apoio, sem hardcodar entidade estadual como universal. Aciona:
  quando o usuário quer fiscalizar um ente e é preciso descobrir onde ele publica seus atos.
---

# localizador-diario-oficial — onde o diário do ente vive

Antes de ler qualquer ato, é preciso saber **onde ele foi publicado**. Não existe um "diário oficial
do Brasil" único no nível municipal — a publicação é fragmentada por ente (pesquisa §2.1). Esta skill
é **camada de suporte**: o produto é o roteamento do vício até a peça (C3), não a varredura. A
varredura já tem substituto gratuito maduro (Querido Diário), então aqui a honestidade sobre
cobertura é obrigatória — nunca prometemos ver "todo diário oficial do Brasil".

## Quando esta skill entra

- O usuário nomeou um ente-alvo (prefeitura, governo estadual, órgão federal) e é preciso descobrir
  onde ele publica seus atos.
- A varredura (`leitor-diario-oficial`) precisa de uma fonte concreta para começar.
- O usuário pergunta "onde vejo o que a prefeitura X publicou?".

## Passo 1 — classifique a esfera do ente

| Esfera | Onde o diário vive | Nível de certeza |
|---|---|---|
| **União** | Diário Oficial da União (DOU) — `imprensanacional.gov.br`, fonte única e estável | Alto |
| **Estado / DF** | Diário Oficial do Estado (DOE), **um por UF**, geralmente com portal próprio | Alto — mas o nome/URL do portal varia por UF: resolva o do estado-alvo, não presuma |
| **Município** | Fragmentado — quatro cenários abaixo (passo 2) | **Variável — declare a incerteza** |

A esfera vem da triagem do `opositor-master` (municipal / estadual / federal). Se ainda não estiver
definida, resolva-a primeiro.

## Passo 2 — para município, resolva qual dos quatro cenários (§2.1)

O município publica em **um** destes — descubra qual antes de tentar ler:

- **(a) Diário oficial próprio do município** — padrão das grandes capitais; portal municipal com
  publicação regular e, às vezes, busca.
- **(b) Diário Oficial dos Municípios de associação estadual** — padrão em quase todos os estados: uma
  associação estadual de municípios mantém um diário conjunto. **Exemplo** (não regra universal): em
  Santa Catarina existe o modelo DOM/SC mantido por associação catarinense de municípios; **a sigla e
  a entidade mudam por UF** — resolva a entidade real do estado-alvo, marque `[VERIFICAR ENTIDADE/UF]`
  e **nunca** hardcode "DOM/SC" como se valesse para o Brasil inteiro.
- **(c) Empresa privada de imprensa oficial** — o município contrata um terceiro para publicar; a
  fonte é o portal desse contratado, não do município.
- **(d) Pior caso — PDF solto ou mural físico** — municípios pequenos sem padrão: um PDF avulso num
  site municipal, ou até publicação em mural físico. Aqui a varredura automática **não alcança** —
  declare a lacuna, não finja cobertura.

## Passo 3 — ofereça o agregador aberto como apoio (não como promessa)

O **Querido Diário** (Open Knowledge Brasil) raspa e indexa diários de **mais de 350 municípios** via
API pública, com busca em linguagem natural (pesquisa §2.1 e §5). Use-o como **apoio** para os entes
que ele cobre. Mas:

- Ele **não cobre** os ~5.570 municípios brasileiros — a lacuna de cobertura é reconhecida pela
  própria OKBR.
- Ele é uma **biblioteca de busca**, não aponta vício, não roteia órgão, não redige peça — nada do
  que é o núcleo do produto. É insumo da varredura, não o produto.

## Passo 4 — registre a fonte resolvida (entra no lastro)

Devolva a fonte encontrada em formato reutilizável pelo `leitor-diario-oficial` e pelas travas de
lastro (P1/P5): **nome da fonte · esfera · URL (ou "sem URL — PDF/mural") · cobertura estimada ·
data da checagem**. Onde a fonte não pôde ser resolvida com certeza, devolva `[FONTE NÃO RESOLVIDA]`
em vez de apontar um portal genérico que pode não ser o do ente.

## Travas / limites

- **Cobertura é PARCIAL e declarada.** O produto é o roteamento, não a varredura (invariante #4). Nunca
  prometa "todo diário oficial do Brasil"; para o cenário (d) e para municípios fora dos ~350 do
  Querido Diário, declare a lacuna.
- **Nunca hardcode entidade estadual como universal.** "DOM/SC" é **exemplo**, não regra — a entidade
  que mantém o diário conjunto muda por UF; resolva a real ou marque `[VERIFICAR ENTIDADE/UF]`.
- **Não invente URL.** Fonte não resolvida com certeza → `[FONTE NÃO RESOLVIDA]`, nunca um portal
  genérico presumido.
- **Esta skill só localiza.** Ler os atos é do `leitor-diario-oficial`; classificar vício é do
  `catalogador-vicios`; rotear é de C3.
- Autoria "IA Combativa". Não é aconselhamento jurídico — é resolução de fonte.
