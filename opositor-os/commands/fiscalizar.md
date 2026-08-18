---
description: Varre o diário oficial e cataloga vícios: localiza, lê, aplica o catálogo e roteia cada achado.
---

# /fiscalizar

Varre e cataloga um ato publicado — da localização do diário oficial ao roteamento do vício.

**Skills, nesta ordem:**
1. `localizador-diario-oficial` — resolve **onde** o diário do ente vive (município próprio, DOM de
   associação estadual, privado ou mural). Cobertura **declarada parcial**, nunca prometida universal.
2. `leitor-diario-oficial` — extrai os atos publicados.
3. `catalogador-vicios` — aplica o catálogo dos 14 vícios, cada um rastreado ao artigo exato.
4. `roteador-vicio-orgao` — vira cada vício em **órgão + peça + prazo** (a chave TCU × TCE é a origem
   da verba: federal repassada = TCU; própria = TCE).

A varredura é camada de **suporte** — o produto é o roteamento. Um achado sem ato publicado com
URL/data + norma violada não vira peça: devolve `[FALTA LASTRO]`.

Feche por `validador-opositor-vigente` e `suprema-corte-opositor`. Nenhuma citação sem âncora em `context/`.
