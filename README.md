# Hindsight — memória para agentes que aprende

[![Hindsight — memória que aprende](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-hindsight/guia/index.html)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O Hindsight é um sistema de memória de longo prazo para agentes de IA, criado pela Vectorize e aberto sob licença MIT. Ele serve para quem monta agentes, bots ou assistentes que precisam lembrar de conversas e decisões de uma sessão para outra. Em vez de só guardar o histórico, ele extrai fatos, junta os repetidos e forma crenças com prova, e assim o agente aprende com o tempo. Para usar, você precisa de Python 3.11 ou Docker e de um modelo de linguagem, que pode ser a sua assinatura do Claude, do Codex ou um modelo local.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-hindsight/guia/**

## Sobre este repositório

Este é um **espelho** de [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) (commit `d5b1d42`, 14/10/2026, versão 1.0.0), mantido pelo ARCKHÉ AI com um guia em português, inglês e espanhol. Todo o código e o crédito são da **Vectorize AI, Inc.** ([LICENSE](LICENSE), MIT).

- O README original, em inglês, está em [README.upstream.md](README.upstream.md).
- Os workflows de CI do projeto original foram retirados do espelho (só fica o deploy do guia).
- Para instalar o plugin oficial, use o repositório original: `claude plugin marketplace add vectorize-io/hindsight`.

## Começo rápido (local, sem chave de API)

```bash
pip install hindsight-embed
hindsight-embed configure \
  --env HINDSIGHT_API_LLM_PROVIDER=claude-code \
  --env HINDSIGHT_API_EMBEDDINGS_LOCAL_MODEL=BAAI/bge-m3
hindsight-embed memory retain default "O usuário prefere respostas curtas"
hindsight-embed memory recall default "Como o usuário gosta das respostas?"
hindsight-embed memory reflect default "Que padrões aparecem nas preferências?"
```

O provedor `claude-code` usa a sua assinatura Claude Pro/Max (uso pessoal e local, segundo a documentação). O `BAAI/bge-m3` troca os vetores padrão, que são só em inglês, por um modelo multilíngue.

---

[ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-hindsight/guia/index.html) · conteúdo aberto e gratuito sobre IA na prática
