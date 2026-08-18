# opositor-os — regras internas

## Identidade
Ferramenta de **cidadania instrumentada** (não-advogado). Fiscalização de ato público: do vício
publicado no diário oficial à peça roteada no órgão certo. **Apartidável por desenho** — qualquer
cidadão, de qualquer partido, contra qualquer gestão. Orquestrador `opositor-master`. 22 skills em 6 camadas.

## Invioláveis
1. **Nenhuma citação sem lastro no `context/`.** Artigo, súmula, tema, prazo ou pena que não estiver
   nos anexos não é citado — escreve-se `[FALTA LASTRO]` ou `[VERIFICAR]`.
2. **As 7 travas de `context/travas-postura.md` são inegociáveis** e passam ANTES de qualquer peça.
   Toda peça é **pedido de apuração**, nunca afirmação de culpa (P2). O aviso do CP 339 + Lei 8.429
   art. 19 (+ CE 326-A na janela) é mostrado ANTES de gerar (P3).
3. **As 11 travas de `context/travas-defasagem.md`** governam o `validador-opositor-vigente` — cada
   uma nasceu de "a lei mudou": EC 139/2026, CP 339 red. 2020, CE 326-A (2019), reforma da improbidade 2021.
4. **O produto é o roteamento, não a varredura.** A varredura (C2) é camada de suporte, com cobertura
   **declarada parcial** — nunca prometer "todo diário oficial do Brasil".
5. **A chave TCU × TCE é a origem da verba** (CF 70 p.ú.): federal repassada = TCU; própria = TCE.
6. **Corte de leigo × advogado:** entrega direto o que o leigo protocola sozinho (LAI, representação,
   denúncia à Câmara, impugnação de edital); empacota **dossiê e roteia** o que exige advogado
   (ação popular, MS → `civel-adv-os`).

## Fronteiras — apontar, nunca duplicar
`eleitoral-adv-os` (a fronteira central — o opositor nunca redige peça eleitoral; ver
`context/eleitoral-fronteira.md`) · `civel-adv-os` (ação popular litigada, MS) · `licitacoes-adv-os`
(contencioso pleno de licitação/TCU — o opositor só faz a impugnação administrativa do art. 164) ·
`juris-adv-os` (validação de citação) · `calculosjudiciais-adv-os` (percentual de aditivo/gasto com pessoal).

## Regras técnicas de plugin
- Pasta de skill contém **apenas** `SKILL.md`.
- `SKILL.md` ≤ 11.264 bytes · `description` ≤ 1024 caracteres.
- `hooks.json` no schema **WRAPPED** com `SessionStart` rodando `echo` — **nunca `python`**.
- `plugin.json` com os 4 campos canônicos.

## Gate antes de qualquer entrega
`bash PLAYBOOK/templates/gate-cowork.sh plugin-opositor <marketplace>` — FAIL não empacota.
