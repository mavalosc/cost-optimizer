# cost-optimizer

Skill para Claude que optimiza el consumo de tokens en cada sesión: respuestas concisas, model routing inteligente para agentes, effort parameter, higiene de contexto y **handoff de conocimiento**: cada agente traspasa lo que sabe, lo que no sabe y lo que queda pendiente, para que el siguiente no parta de cero.

## Handoff de conocimiento (v2.0)

El error más caro entre sesiones no es olvidar las tareas, sino perder lo aprendido o heredar como "verificado" algo que nunca se comprobó. Por eso el handoff funciona en dos capas:

1. **Archivo del proyecto** (`CLAUDE.md`, `AGENTS.md`, etc.), actualizado en el momento en que se aprende: estado actual con fecha, lecciones aprendidas, cómo se trabaja, decisiones del usuario e histórico.
2. **JSON de sesión** para pegar en un chat nuevo, que apunta a ese archivo.

Cada lección se clasifica como ✅ verificada (con evidencia), 🔁 corregida, ❓ no sabemos, ⚠️ supuesto sin verificar o 🚧 pendiente. El agente que recibe el handoff **verifica antes de confiar** y le informa al usuario qué sabe, qué no y qué falta.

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
| Scripts para trabajo masivo (no agentes) | El script no gasta tokens mientras corre |
| Handoff de conocimiento (archivo + JSON v2.0) | El siguiente agente no redescubre ni repite errores |

## Atribuciones

Esta skill fue construida sintetizando ideas y técnicas de múltiples fuentes:

- **[TokenWise](https://github.com/CodeShuX/tokenwise)** por CodeShuX — estrategias de model routing y selección de modelo por complejidad de tarea.
- **[claude-cost-optimization](https://github.com/adaptationio/skrillz)** por adaptationio/skrillz — effort parameter, regla de 2K tokens para delegación, y compresión de output.
- **[cost-lean-orchestration](https://github.com/itzTiru)** por itzTiru — orquestación lean de agentes y minimización de overhead.
- **vibe-skill** — routing por costo en flujos de agentes.
- **[7 Rules to Cut Claude Code Bills](https://www.qodo.ai/blog/7-rules-to-cut-claude-code-bills-by-50-percent/)** por Qodo — reglas prácticas de ahorro de tokens en Claude Code.

## Historial de versiones

- **2.0 (2026-12-02):** handoff de conocimiento. Dos capas (archivo durable + JSON), actualización en el momento en que se aprende, lecciones clasificadas (verificado, corregido, no sabemos, supuesto, pendiente), JSON v2.0, resumen para el usuario, verificación al recibir y reglas (sin secretos, fechas absolutas). Nueva regla de scripts para trabajo masivo. Nace de la experiencia de un proyecto donde un handoff con supuestos no verificados hizo perder más de la mitad del contenido en la primera pasada.
- **1.0 (2026-11-28):** versión inicial con respuestas breves, model routing, effort, handoff JSON e higiene de contexto.

## Licencia

MIT
