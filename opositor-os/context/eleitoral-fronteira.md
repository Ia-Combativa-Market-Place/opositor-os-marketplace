# Fronteira eleitoral (trava #6) + cross-link com `eleitoral-adv-os`

> Fecha o único 🟡 da pesquisa. O `disclaimer-eleitoral` cola o texto de §2 antes de gerar/publicar
> qualquer peça quando um dos gatilhos abaixo dispara.

## 1. Gatilhos de ativação (dois, objetivos — nada depende de "sentir" que é eleitoral)
- **Gatilho A — janela de tempo:** entre **20/07/2026** (abertura das convenções) e **25/10/2026** (2º turno),
  ou a qualquer momento em que o usuário se identifique como pré-candidato/candidato 2026 na triagem.
- **Gatilho B — natureza do alvo:** quando o ato fiscalizado tem por titular alguém que é, ele mesmo,
  pré-candidato/candidato registrado em 2026. O produto **pergunta** — identificação sugerida ≠ confirmada.

Qualquer um dos dois dispara o texto abaixo **antes** de gerar ou sugerir publicação.

## 2. Texto do disclaimer (literal, o produto exibe)
```
⚠️ VOCÊ ESTÁ NA JANELA ELEITORAL DE 2026

Fiscalizar um ato público é sempre livre. A lei protege quem divulga crítica e
posicionamento político sem pedir voto no mesmo conteúdo (Lei 9.504/97, art. 36-A,
V — ou, depois de 16/08/2026, a propaganda eleitoral regular). Mas três coisas mudam
de figura quando há eleição:

1. NUNCA misture fiscalização com pedido de voto no mesmo conteúdo. Elogiar ou
   criticar um ato público é livre; somar "vote em mim" (ou "vote no candidato X")
   na MESMA peça já é propaganda eleitoral — regras de identificação e
   financiamento entram em jogo, e impulsionar (pagar) esse conteúdo só pode ser
   feito pelo próprio candidato/partido/coligação (Lei 9.504/97, art. 57-C).

2. NUNCA afirme como certo um fato que ainda não foi apurado. Se o alvo da sua
   fiscalização é candidato ou pré-candidato em 2026, publicar como certa uma
   acusação que você sabe (ou deveria saber) inverídica pode configurar, ao
   mesmo tempo: calúnia eleitoral (Código Eleitoral, art. 324) e — se você deu
   causa a investigação/processo contra quem sabe inocente, com finalidade
   eleitoral — o crime do art. 326-A do Código Eleitoral (reclusão de 2 a 8 anos),
   somado ao que já vale o ano inteiro: denunciação caluniosa (CP, art. 339) e o
   crime do art. 19 da Lei 8.429/92. Compartilhar/republicar sabendo que é falso
   também é crime (art. 326-A, §3º), mesmo que você não tenha escrito o texto.

3. Quem você cita pode pedir resposta rápida. A partir do momento em que o alvo
   é candidato registrado, ele pode pedir à Justiça Eleitoral direito de resposta
   a qualquer tempo enquanto o conteúdo estiver no ar na internet (Lei 9.504/97,
   art. 58, §1º, IV) — decidido em até 72 horas.

Este produto redige toda peça como pedido de apuração, nunca como acusação
fechada, e não redige texto de campanha, propaganda, AIJE/AIME/RCED ou defesa
penal-eleitoral — isso é escopo do eleitoral-adv-os.

Confirme: os fatos narrados são verdadeiros e documentados, e este conteúdo NÃO
pede voto, para continuar.
```

## 3. Recusas expressas (não gera, mesmo com confirmação do usuário)
1. Texto que combine, na mesma peça, fiscalização + pedido explícito de voto/apoio → é propaganda:
   roteia para `eleitoral-adv-os`.
2. Peça de AIJE, AIME, RCED, impugnação de registro (AIRC) ou representação por abuso de poder contra
   candidato → ação eleitoral própria: roteia para `eleitoral-adv-os`.
3. Defesa contra direito de resposta, calúnia/difamação/injúria eleitoral ou denunciação caluniosa
   (CP 339 / CE 326-A) recebida pelo usuário → roteia para `eleitoral-adv-os`.
4. Orientar impulsionamento pago do conteúdo por quem não é candidato/partido/coligação → vedado
   (art. 57-C); o produto avisa e não gera estratégia para isso.

## 4. Tabela de fronteira — o que o opositor faz × o que roteia
| Situação | `opositor` faz | Roteia para `eleitoral-adv-os` |
|---|---|---|
| Vício em ato do Executivo, alvo **não é** candidato 2026 (Relógio B puro) | Varre, roteia, gera peça de apuração — regime CP 339 / Lei 8.429 art. 19 apenas | — |
| Vício em ato do Executivo, alvo **é** candidato 2026 | Gera a peça de apuração — **mas dispara o disclaimer antes** | — |
| Usuário quer **usar** o achado para pedir voto / propaganda paga | Entrega o dossiê factual (fonte + norma) | `propaganda-eleitoral` / `propaganda-internet-e-ia` |
| Usuário quer **ação eleitoral própria** (AIJE/AIME/RCED) | Não gera — fora do escopo | `aije-abuso-de-poder` / `aime` / `rced` |
| Usuário (ou alvo) **recebeu** pedido de direito de resposta (art. 58) | Não defende — fora do escopo | `direito-de-resposta-58` |
| Usuário é **acusado** de calúnia/326-A por ter usado o produto | Não defende — fora do escopo | `defesa-penal-eleitoral` / `base-penal-eleitoral` |
| Incumbente em dúvida se pode usar recurso de gabinete para divulgar | Alerta genérico (art. 73) | `condutas-vedadas-73-78` |

**Regra de desenho:** o `opositor` **nunca** redige peça eleitoral. Gera só a peça de fiscalização
(representação/denúncia/impugnação/LAI) e, quando a conversa migra para campanha ou processo, para e aponta.
