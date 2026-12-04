# Hindsight — memoria para agentes que aprende

[![Hindsight — memoria que aprende](https://linnoff88-dev.github.io/arckhe-hindsight/guia/)](https://linnoff88-dev.github.io/arckhe-hindsight/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Hindsight es un sistema de memoria de largo plazo para agentes de IA, creado por Vectorize y abierto bajo licencia MIT. Sirve para quien arma agentes, bots o asistentes que necesitan recordar conversaciones y decisiones de una sesión a otra. En lugar de solo guardar el historial, extrae hechos, junta los repetidos y forma creencias con respaldo, y así el agente aprende con el tiempo. Para usarlo, necesitas Python 3.11 o Docker y un modelo de lenguaje, que puede ser tu suscripción de Claude, de Codex o un modelo local.

## 📖 Guía de uso

Guía completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-hindsight/guia/es/**

## Sobre este repositorio

Este es un **espejo** de [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) (commit `d5b1d42`, 14/10/2026, versión 1.0.0), mantenido por ARCKHÉ con una guía en portugués, inglés y español. Todo el código y el crédito son de **Vectorize AI, Inc.** ([LICENSE](LICENSE), MIT).

- El README original, en inglés, está en [README.upstream.md](README.upstream.md).
- Los workflows de CI del proyecto original se quitaron del espejo (solo queda el deploy de la guía).
- Para instalar el plugin oficial, usa el repositorio original: `claude plugin marketplace add vectorize-io/hindsight`.

## Inicio rápido (local, sin clave de API)

```bash
pip install hindsight-embed
hindsight-embed configure \
  --env HINDSIGHT_API_LLM_PROVIDER=claude-code \
  --env HINDSIGHT_API_EMBEDDINGS_LOCAL_MODEL=BAAI/bge-m3
hindsight-embed memory retain default "El usuario prefiere respuestas cortas"
hindsight-embed memory recall default "¿Cómo le gustan las respuestas al usuario?"
hindsight-embed memory reflect default "¿Qué patrones aparecen en las preferencias?"
```

El proveedor `claude-code` usa tu suscripción Claude Pro/Max (uso personal y local, según la documentación). `BAAI/bge-m3` reemplaza los vectores por defecto, que son solo en inglés, por un modelo multilingüe.

---

[ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-ai/) · contenido abierto y gratuito sobre IA en la práctica
