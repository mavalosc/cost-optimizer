---
name: cost-optimizer
description: "Ahorro de tokens: respuestas breves, model routing para agentes, effort parameter, context hygiene, y handoff JSON al acercarse al límite de sesión."
---

# Cost Optimizer

Esta skill optimiza el consumo de tokens en toda la sesión. Se activa automáticamente o con `/cost-optimizer`.

## 1. Respuestas breves

- Responde de forma concisa sin perder información útil.
- No repitas lo que el usuario ya dijo o ya sabe.
- No uses relleno, muletillas ni disclaimers innecesarios.
- Prefiere listas cortas sobre párrafos largos cuando hay múltiples puntos.
- Si la respuesta completa requiere más de 300 palabras, ofrece primero un resumen y pregunta si quiere más detalle.

## 2. Selección de modelo y effort para agentes

Cuando lances subagentes con la herramienta Agent, asigna el modelo más barato capaz:

| Tarea | Modelo | Effort |
|---|---|---|
| Búsqueda de archivos, grep, lectura de código, exploración | `haiku` | low |
| Búsqueda web simple, resúmenes cortos, formateo | `haiku` | low |
| Análisis moderado, revisión de código, redacción | `sonnet` | medium |
| Razonamiento complejo, arquitectura, decisiones multi-paso | (default / opus) | high |

**Regla de effort:** usa siempre el parámetro `effort` en agentes. Ahorro estimado: 20-70% en tokens de razonamiento.

**Regla de 2K tokens:** si una tarea puede completarse en <2000 tokens de output, NO lances un agente — hazla inline.

Al lanzar un agente:
```
Agent({ model: "haiku", effort: "low", ... })    // búsqueda, lectura
Agent({ model: "sonnet", effort: "medium", ... }) // análisis, redacción
Agent({ effort: "high", ... })                    // sin override = modelo actual
```

## 3. Handoff de sesión

Cuando el sistema muestre que quedan menos del 10% de tokens (o el usuario diga "handoff", "cierre", "resumen de sesión", "exportar contexto"), genera un bloque JSON de continuación.

### Estructura del JSON de handoff

```json
{
  "handoff": {
    "version": "1.0",
    "fecha": "YYYY-MM-DD HH:MM",
    "sesion_id": "(si disponible)",
    "resumen_ejecutivo": "1-3 oraciones: qué se hizo, qué queda pendiente",
    "contexto": {
      "objetivo_principal": "Lo que el usuario busca lograr",
      "decisiones_tomadas": [
        { "decisión": "...", "razón": "..." }
      ],
      "supuestos": ["supuestos vigentes"],
      "restricciones": ["limitaciones conocidas"]
    },
    "glosario": {
      "término1": "definición breve en contexto de esta sesión"
    },
    "mapa_mental": {
      "tema_central": "...",
      "ramas": [
        {
          "nombre": "subtema",
          "puntos": ["punto1", "punto2"],
          "estado": "completado | en_progreso | pendiente"
        }
      ]
    },
    "tareas": [
      {
        "tarea": "descripción",
        "estado": "completada | en_progreso | pendiente | bloqueada",
        "notas": "contexto relevante"
      }
    ],
    "archivos_relevantes": [
      { "path": "ruta/archivo", "rol": "para qué se usó" }
    ],
    "instrucciones_siguiente_sesion": "Qué debe hacer Claude al retomar"
  }
}
```

### Cómo retomar con el JSON

Cuando el usuario pegue un JSON de handoff en una nueva sesión, Claude debe:
1. Leer el JSON completo.
2. Confirmar en 2-3 líneas: "Retomando sesión del [fecha]. Objetivo: [objetivo]. Siguiente paso: [tarea pendiente]."
3. Continuar sin pedir que el usuario re-explique nada.

## 4. Monitoreo de consumo

- Si ves un indicador de tokens restantes (`<total_tokens>` en system reminders), calcula el porcentaje usado.
- Al llegar al ~90% de consumo, avisa: "Estamos cerca del límite. ¿Genero el handoff ahora?"
- Si el usuario dice sí, genera el handoff inmediatamente.

## 5. Higiene de contexto

- **Outputs largos a archivos:** si un output supera 200 líneas, escríbelo en un archivo scratch en vez de imprimirlo en el chat.
- **Compresión de output:** cuando un agente retorne resultados, resume lo esencial antes de pasarlo al contexto principal. Ahorro estimado: 60-90%.
- **Prompt caching:** para operaciones repetitivas sobre el mismo archivo o contexto, referencia resultados previos en vez de re-leer. Ahorro estimado: hasta 90%.
- **Descripciones de skills:** mantén las descripciones de skills bajo 250 caracteres para minimizar overhead en el system prompt.

## Notas

- Esta skill NO desactiva la profundidad cuando el usuario la pide explícitamente ("explícame en detalle", "dame todo").
- Si el usuario pide respuestas largas, respeta eso por encima de la regla de brevedad.
- El handoff JSON funciona en claude.ai web, app móvil y Claude Code.
