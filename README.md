# Hindsight â€” memÃ³ria para agentes que aprende

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Hindsight â€” memÃ³ria que aprende](guia/assets/banner.jpg)](https://inematds.github.io/hindsight/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O Hindsight Ã© um sistema de memÃ³ria de longo prazo para agentes de IA, criado pela Vectorize e aberto sob licenÃ§a MIT. Ele serve para quem monta agentes, bots ou assistentes que precisam lembrar de conversas e decisÃµes de uma sessÃ£o para outra. Em vez de sÃ³ guardar o histÃ³rico, ele extrai fatos, junta os repetidos e forma crenÃ§as com prova, e assim o agente aprende com o tempo. Para usar, vocÃª precisa de Python 3.11 ou Docker e de um modelo de linguagem, que pode ser a sua assinatura do Claude, do Codex ou um modelo local.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/hindsight/guia/**

## Sobre este repositÃ³rio

Este Ã© um **espelho** de [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) (commit `d5b1d42`, 14/10/2026, versÃ£o 1.0.0), mantido pelo INEMA com um guia em portuguÃªs, inglÃªs e espanhol. Todo o cÃ³digo e o crÃ©dito sÃ£o da **Vectorize AI, Inc.** ([LICENSE](LICENSE), MIT).

- O README original, em inglÃªs, estÃ¡ em [README.upstream.md](README.upstream.md).
- Os workflows de CI do projeto original foram retirados do espelho (sÃ³ fica o deploy do guia).
- Para instalar o plugin oficial, use o repositÃ³rio original: `claude plugin marketplace add vectorize-io/hindsight`.

## ComeÃ§o rÃ¡pido (local, sem chave de API)

```bash
pip install hindsight-embed
hindsight-embed configure \
  --env HINDSIGHT_API_LLM_PROVIDER=claude-code \
  --env HINDSIGHT_API_EMBEDDINGS_LOCAL_MODEL=BAAI/bge-m3
hindsight-embed memory retain default "O usuÃ¡rio prefere respostas curtas"
hindsight-embed memory recall default "Como o usuÃ¡rio gosta das respostas?"
hindsight-embed memory reflect default "Que padrÃµes aparecem nas preferÃªncias?"
```

O provedor `claude-code` usa a sua assinatura Claude Pro/Max (uso pessoal e local, segundo a documentaÃ§Ã£o). O `BAAI/bge-m3` troca os vetores padrÃ£o, que sÃ£o sÃ³ em inglÃªs, por um modelo multilÃ­ngue.

---

[INEMA.CLUB](https://inema.club) Â· conteÃºdo aberto e gratuito sobre IA na prÃ¡tica

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>