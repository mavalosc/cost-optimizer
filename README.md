# cost-optimizer

Skill para Claude que optimiza el consumo de tokens en cada sesión: respuestas concisas, model routing inteligente para agentes, effort parameter, higiene de contexto y handoff JSON para continuidad entre sesiones.

## Instalación

Copia `SKILL.md` a tu directorio de skills de Claude, o usa el contenido como instrucción de sistema.

## Estrategias incluidas

| Estrategia | Ahorro estimado |
|---|---|
| Model routing (haiku → sonnet → opus) | Variable según tarea |
| Effort parameter en agentes | 20-70% |
| Regla de 2K tokens (inline vs agente) | Evita overhead de agentes |
| Compresión de output de agentes | 60-90% |
| Prompt caching / reutilización de contexto | Hasta 90% |
| Outputs largos a archivos scratch | Reduce contexto activo |
| Handoff JSON para sesiones largas | Continuidad sin re-explicar |

## Atribuciones

Esta skill fue construida sintetizando ideas y técnicas de múltiples fuentes:

- **[TokenWise](https://github.com/CodeShuX/tokenwise)** por CodeShuX — estrategias de model routing y selección de modelo por complejidad de tarea.
- **[claude-cost-optimization](https://github.com/adaptationio/skrillz)** por adaptationio/skrillz — effort parameter, regla de 2K tokens para delegación, y compresión de output.
- **[cost-lean-orchestration](https://github.com/itzTiru)** por itzTiru — orquestación lean de agentes y minimización de overhead.
- **vibe-skill** — routing por costo en flujos de agentes.
- **[7 Rules to Cut Claude Code Bills](https://www.qodo.ai/blog/7-rules-to-cut-claude-code-bills-by-50-percent/)** por Qodo — reglas prácticas de ahorro de tokens en Claude Code.

## Licencia

MIT
