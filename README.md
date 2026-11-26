# Hindsight ê¢â¬â memêÂ³ria para agentes que aprende

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Hindsight ê¢â¬â memêÂ³ria que aprende](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O Hindsight êÂ© um sistema de memêÂ³ria de longo prazo para agentes de IA, criado pela Vectorize e aberto sob licenêÂ§a MIT. Ele serve para quem monta agentes, bots ou assistentes que precisam lembrar de conversas e decisêÂµes de uma sessêÂ£o para outra. Em vez de sêÂ³ guardar o histêÂ³rico, ele extrai fatos, junta os repetidos e forma crenêÂ§as com prova, e assim o agente aprende com o tempo. Para usar, vocêÂª precisa de Python 3.11 ou Docker e de um modelo de linguagem, que pode ser a sua assinatura do Claude, do Codex ou um modelo local.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## Sobre este repositêÂ³rio

Este êÂ© um **espelho** de [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) (commit `d5b1d42`, 14/10/2026, versêÂ£o 1.0.0), mantido pelo ARCKHê com um guia em portuguêÂªs, inglêÂªs e espanhol. Todo o cêÂ³digo e o crêÂ©dito sêÂ£o da **Vectorize AI, Inc.** ([LICENSE](LICENSE), MIT).

- O README original, em inglêÂªs, estêÂ¡ em [README.upstream.md](README.upstream.md).
- Os workflows de CI do projeto original foram retirados do espelho (sêÂ³ fica o deploy do guia).
- Para instalar o plugin oficial, use o repositêÂ³rio original: `claude plugin marketplace add vectorize-io/hindsight`.

## ComeêÂ§o rêÂ¡pido (local, sem chave de API)

```bash
pip install hindsight-embed
hindsight-embed configure \
  --env HINDSIGHT_API_LLM_PROVIDER=claude-code \
  --env HINDSIGHT_API_EMBEDDINGS_LOCAL_MODEL=BAAI/bge-m3
hindsight-embed memory retain default "O usuêÂ¡rio prefere respostas curtas"
hindsight-embed memory recall default "Como o usuêÂ¡rio gosta das respostas?"
hindsight-embed memory reflect default "Que padrêÂµes aparecem nas preferêÂªncias?"
```

O provedor `claude-code` usa a sua assinatura Claude Pro/Max (uso pessoal e local, segundo a documentaêÂ§êÂ£o). O `BAAI/bge-m3` troca os vetores padrêÂ£o, que sêÂ£o sêÂ³ em inglêÂªs, por um modelo multilêÂ­ngue.

---

[ARCKHê AI](https://ARCKHê AI) êÂ· conteêÂºdo aberto e gratuito sobre IA na prêÂ¡tica

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>