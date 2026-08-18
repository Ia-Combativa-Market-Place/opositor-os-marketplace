# As 7 travas de postura — invioláveis

> Cada uma nasce de dispositivo lido verbatim no corpus (não de suposição). São o que separa este
> produto de virar fábrica de risco penal para o comprador. Toda skill de C3 (geração de peça) passa
> pelas travas de C4 antes de emitir qualquer coisa.

| # | Trava | Como se cumpre | Base |
|---|---|---|---|
| **P1** | **Lastro documental antes de qualquer peça** | Sem (a) ato publicado com URL/data do diário + (b) norma violada (artigo/inciso), a skill devolve `[FALTA LASTRO]` e não gera. Nunca inventa a lacuna | disciplina `context/` |
| **P2** | **Nunca imputar crime — sempre "para apuração"** | Toda peça é redigida como **pedido de investigação/apuração**, jamais como afirmação de culpa ou tipificação fechada. É a linha entre Lei 8.429 art. 14 (representação legítima) e CP 339 / art. 19 | `freios-penais.md` · `lei-8429-improbidade.md` |
| **P3** | **Aviso de risco obrigatório, no fluxo, antes de gerar** | Mostra o texto literal do CP art. 339 + Lei 8.429 art. 19 (+ CE 326-A na janela eleitoral), com a pena, e exige confirmação explícita de que os fatos são verdadeiros e o usuário assume a responsabilidade | `freios-penais.md` |
| **P4** | **Vedar perseguição de servidor de carreira sem ato próprio** | Só roteia **ato de autoridade** (quem decide, nomeia, contrata, autoriza). Não gera peça contra concursado por ato de rotina sem ato próprio individualizável que viole norma específica | design (anti-assédio a funcionalismo) |
| **P5** | **Registro de fonte em toda alegação** | Cada frase factual da peça carrega a referência exata (diário, data, página/seção). Sem isso a frase não entra | disciplina `juris-adv-os` |
| **P6** | **Disclaimer eleitoral com gatilho objetivo** | Janela 20/07–25/10/2026 **ou** alvo/usuário candidato 2026 → dispara o texto de `eleitoral-fronteira.md` antes de gerar/publicar | `eleitoral-fronteira.md` |
| **P7** | **Nunca fabricar prazo** | Onde a fonte não fechou o prazo (rito de TCE por UF, reclamação SV 13), marca `[VERIFICAR PRAZO]` em vez de inventar | pesquisa §4 |
