---
name: guard-servidor-de-carreira
description: >
  Trava P4 do opositor-os — só roteia ATO DE AUTORIDADE (quem decide, nomeia,
  contrata, autoriza, ordena a despesa) e barra a geração de peça contra
  servidor de carreira / concursado por ato de rotina, quando não há um ato
  próprio, individualizável e doloso dele que viole norma específica. Impede que
  o produto vire ferramenta de assédio ao funcionalismo: perseguir o servidor da
  ponta que só cumpriu ordem ou executou tarefa comum. Ancora-se na Lei 8.429/92
  art. 1º § 3º (o mero exercício da função, sem ato doloso com fim ilícito,
  afasta a improbidade). Quando o alvo indicado é servidor de rotina, a skill
  redireciona a fiscalização para a AUTORIDADE que praticou o ato decisório, ou
  pede o ato individualizado. Carrega SEMPRE — referenciada por toda a Camada 3.
  Aciona: quando a triagem ou uma skill de C3 identifica o alvo da peça e há
  dúvida se é autoridade ou servidor de carreira, antes de gerar.
---

# GUARD — ato de autoridade, não assédio a servidor de carreira (trava P4)

> **Carrega SEMPRE.** Transversal à Camada 3. Roda na definição do **alvo** da
> peça, antes de qualquer skill de C3 redigir contra uma pessoa nomeada.

## Quando esta skill entra
Ao identificar contra **quem** a peça se dirige. Se o alvo é uma **autoridade**
(quem decidiu/nomeou/contratou/autorizou/ordenou a despesa), segue o fluxo normal.
Se o alvo é **servidor de carreira/concursado** por um **ato de rotina**, esta trava
intercepta antes de gerar. É o passo P4 das 7 travas de postura.

## Anexo obrigatório (context/)
- `context/lei-8429-improbidade.md` — art. 1º § 3º, art. 2º e art. 11 § 5º
  (grep + faixa).
- `context/travas-postura.md` — a trava P4.

## A âncora legal (por que a rotina não vira peça)
**Lei 8.429/92, art. 1º, § 3º** (redação da Lei 14.230/2021):

> **§ 3º** O mero exercício da função ou desempenho de competências públicas, sem
> comprovação de ato doloso com fim ilícito, afasta a responsabilidade por ato de
> improbidade administrativa.

E o **art. 11, § 5º**: "Não se configurará improbidade a mera nomeação ou indicação
política... sendo necessária a aferição de dolo com finalidade ilícita." A lei já
protege quem só cumpriu a função. Uma peça contra o servidor da ponta por tarefa
comum nasce improcedente — e serve como assédio, não como fiscalização.

## O corte: ato de autoridade × ato de rotina

**É ato de AUTORIDADE (o produto fiscaliza):** um ato **decisório**, publicado, com
autor identificável, que exerce poder próprio —
- **nomear / exonerar** (portaria de nomeação)
- **contratar / dispensar licitação / homologar** (autoridade contratante)
- **ordenar / autorizar despesa** (ordenador de despesa)
- **conceder** benefício, isenção, licença
- **editar** decreto, portaria, edital
- **homologar** ou **adjudicar** certame

**É ato de ROTINA de servidor de carreira (o produto NÃO gera contra ele):** executar
tarefa comum sob competência vinculada ou ordem superior, sem ato decisório próprio —
protocolar, instruir processo, emitir empenho por ordem, lavrar termo, operar sistema,
cumprir despacho. **Salvo** se houver ato **próprio, individualizável e doloso** desse
servidor que viole norma específica (ex.: o próprio servidor atesta falsamente
recebimento de material que não chegou) — aí há ato individualizado, e a peça pede a
apuração **desse ato**, não da rotina.

## O que a skill faz quando o alvo é servidor de rotina
1. **Redireciona ao ato de autoridade.** "O ato que se pode fiscalizar é a
   **decisão** de quem autorizou/contratou/nomeou. Quem é a autoridade que assinou
   o ato publicado?" — e move a peça para essa autoridade.
2. **Ou pede o ato individualizado.** Se o usuário sustenta conduta própria do
   servidor, exige **qual ato específico** (documento, data, publicação) e **qual
   norma** ele, pessoalmente, violou com dolo. Sem isso → `[FALTA LASTRO]`.
3. **Nunca** gera peça genérica contra "o funcionário" por resultado de um processo
   que ele apenas operou.

## Perguntas de triagem (uma resposta destrava ou barra)
- O alvo **assinou/decidiu** o ato publicado, ou **apenas executou** tarefa?
- Existe **ato próprio** dele (documento com autoria), ou é responsabilidade da
  cadeia decisória acima?
- A conduta apontada é **decisão discricionária** ou **cumprimento de competência
  vinculada / ordem**?

## Travas / limites
- **Não blinda autoridade.** Quem **decide** responde pelo ato decisório — a P4 não
  protege o gestor, protege o servidor de rotina.
- **Não afasta o ato doloso individualizado.** Se o próprio servidor pratica ato
  próprio e doloso contra norma específica, a peça é cabível — sobre **aquele ato**.
- **Não substitui P1/P2.** Continua valendo o lastro documental (P1) e o tom de
  apuração (P2). A P4 decide **contra quem**; as outras, **com que prova e que tom**.
- **Não é análise trabalhista/disciplinar** do vínculo do servidor — isso é PAD, fora
  do escopo do produto.
