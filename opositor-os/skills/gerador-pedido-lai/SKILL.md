---
name: gerador-pedido-lai
description: >
  Gera o pedido de acesso à informação com base na Lei 12.527/2011 (LAI) — a porta de
  entrada do opositor quando falta o documento que fecharia o vício (ex.: prestação de
  contas de diária, relatório de viagem, contrato, edital). Qualquer interessado pede, por
  qualquer meio, SEM precisar motivar (art. 10 §3º veda exigir o motivo). Registra os prazos
  vigentes: resposta em até 20 dias, prorrogável por mais 10 (art. 11); recurso em 10 dias a
  contar da ciência da negativa (art. 15); e, negado, escalada à autoridade superior e à CGU
  no âmbito federal (art. 16) ou órgão de controle equivalente. Também gera o recurso quando
  o órgão recusa ou silencia. Aciona: quando falta um documento para provar o vício, o órgão
  não publicou algo obrigatório, ou o usuário pede "pedir informação", "fazer um pedido de
  LAI", "e-SIC", "requerer documento público" ou "recorrer de negativa de informação".
---

# Gerador de pedido de acesso à informação (LAI)

## Quando esta skill entra

Quando o vício **ainda não está fechado por falta de documento** — o diário publicou a
concessão de diárias mas não o relatório de viagem; existe um contrato citado mas o
inteiro teor não foi publicado; a suspeita depende de um dado que o órgão deveria ter
divulgado (Lei 12.527 art. 8º). O pedido LAI é o **passo anterior** à representação: obtém a
prova que o `roteador-vicio-orgao` exige antes de rotear. Também gera o **recurso** quando a
resposta é negativa, incompleta ou não vem.

## O que a LAI garante (base literal do corpus)

- **Legitimidade universal, sem motivar** — art. 10: *"Qualquer interessado poderá apresentar
  pedido de acesso a informações… por qualquer meio legítimo, devendo o pedido conter a
  identificação do requerente e a especificação da informação requerida."* E o **art. 10 §3º**:
  *"São vedadas quaisquer exigências relativas aos motivos determinantes da solicitação de
  informações de interesse público."* O usuário **não precisa justificar por que quer**.
- **Informação sobre gasto público é expressamente acessível** — art. 7º, VI: informação sobre
  administração do patrimônio público, uso de recursos, **licitação e contratos**; art. 7º,
  VII, "b": resultado de auditorias e **prestações de contas**.
- **Prazos** — art. 11: acesso imediato quando disponível; senão, resposta em até **20 dias**,
  prorrogável por mais **10** mediante justificativa (§2º). Negativa não fundamentada sujeita
  o responsável a responsabilização (art. 7º §4º; condutas ilícitas no art. 32).

## Estrutura do pedido

1. **Endereçamento** — ao órgão/entidade detentor (SIC/e-SIC do ente). Não precisa de foro
   nem de advogado.
2. **Identificação do requerente** — nome e um meio de contato (o mínimo do art. 10; §1º veda
   exigências que inviabilizem o pedido). **Não** declarar motivo.
3. **Especificação da informação** — pedir o documento com precisão: "cópia integral de
   [contrato/relatório/prestação de contas] referente a [ato publicado em diário, data]".
   Quanto mais específico, menor a chance de recusa por "pedido genérico".
4. **Forma de resposta** — indicar preferência (digital, art. 11 §5º).
5. **Fecho** — data. Sem taxa (art. 12: busca e fornecimento gratuitos; só reprodução pode
   ser ressarcida).

## Estrutura do recurso (negativa ou silêncio)

- **Prazo: 10 dias** a contar da ciência da negativa — art. 15: *"No caso de indeferimento…
  poderá o interessado interpor recurso… no prazo de 10 (dez) dias a contar da sua ciência."*
  Dirigido à **autoridade hierarquicamente superior** à que negou (art. 15, parágrafo único),
  que decide em 5 dias.
- **Escalada federal** — negado ainda, recurso à **CGU** (art. 16), que delibera em 5 dias
  quando o acesso a informação não sigilosa é negado ou prazos são descumpridos. No âmbito
  **estadual/municipal**, a escalada é ao **órgão de controle equivalente** definido em
  legislação própria (art. 45) — onde a autoridade recursal local não está fechada, marca
  `[VERIFICAR]` o órgão por ente, não inventa.
- O recurso narra o pedido, a data, a negativa/silêncio e requer o fornecimento; é **pedido
  de acesso**, não acusação — mas se apontar recusa deliberada (art. 32, I), passa pelo
  aviso.

## Antes de gerar peça acusatória a partir da resposta

Se a resposta LAI **confirma** o vício e o usuário quer partir para representação/denúncia, a
peça seguinte (`gerador-representacao` etc.) passa **antes** pelo `aviso-cp339-art19-e-ce326a`
(P3). O pedido LAI em si é neutro; a acusação que ele viabiliza, não.

## Travas / limites

- **Sem motivar (art. 10 §3º)** — nunca instruir o usuário a "justificar" o pedido.
- **Prazos vigentes**: 20+10 dias (art. 11); recurso em 10 dias (art. 15). Não alterar.
- **Escalada local não fechada → `[VERIFICAR]`** o órgão de controle por ente (P7), não
  inventa "CGU estadual".
- **O pedido é neutro; a acusação derivada passa pelo P3.** Fonte em toda alegação (P5).
- Cita só a Lei 12.527 do `context/`. Informação sigilosa legítima (arts. 23-24) existe — a
  skill não promete acesso a tudo. Fora do corpus → `[VERIFICAR]`.
