---
name: cost-optimizer
description: "Ahorro de tokens: respuestas breves, model routing, effort, higiene de contexto y handoff de conocimiento (qué sé, qué no sé, qué falta) para que el siguiente agente no parta de cero."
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

**Regla de scripts:** el trabajo repetitivo o masivo (descargas, extracción, conversión) lo hace un script que imprime solo resúmenes, no un agente. Un script no gasta tokens mientras corre.

Al lanzar un agente:
```
Agent({ model: "haiku", effort: "low", ... })    // búsqueda, lectura
Agent({ model: "sonnet", effort: "medium", ... }) // análisis, redacción
Agent({ effort: "high", ... })                    // sin override = modelo actual
```

## 3. Handoff de conocimiento

El objetivo: que el siguiente agente (otra sesión, otro modelo u otra herramienta) **no parta de cero** ni repita errores. Un agente debe traspasar **lo que sabe, lo que no sabe y lo que queda pendiente**, e informarlo al usuario.

Lo más caro no es el estado de las tareas, sino el conocimiento ganado con esfuerzo: qué resultó ser cierto, qué era falso, qué funciona y cómo repetirlo. Un handoff que declara como "ya descubierto" algo que nunca se verificó hace más daño que no tener handoff.

### 3.1 Dos capas: archivo durable + JSON de sesión

1. **Archivo del proyecto (durable).** El conocimiento vive en un archivo dentro del proyecto, que el siguiente agente lee solo: `CLAUDE.md` en Claude Code, o el archivo de contexto que use la herramienta (`AGENTS.md`, `GEMINI.md`, `HANDOFF.md`). Secciones fijas:
   - **Estado actual** (con fecha y hora): qué está hecho, qué no, qué archivos son los vigentes.
   - **Lecciones aprendidas:** hechos verificados, correcciones y trampas (formato en 3.3).
   - **Cómo se trabaja:** comandos y herramientas reutilizables (scripts, rutas, pasos), para no reescribir lo que ya funciona.
   - **Decisiones del usuario:** con fecha y motivo.
   - **Histórico:** lo que ya no aplica, separado y marcado como tal.
2. **JSON de handoff (sesión).** Resume la sesión y **apunta** al archivo durable en vez de copiarlo. Sirve para pegarlo en un chat nuevo (claude.ai, móvil u otra herramienta).

Si no hay proyecto con archivos (por ejemplo, un chat en claude.ai), todo va en el JSON.

### 3.2 Cuándo actualizar (no esperar al final)

Anota **en el momento** en que se aprende, no solo al cerrar: la sesión o el entorno pueden perderse sin aviso.

- Al confirmar o descartar un supuesto importante.
- Al corregir un error relevante o descubrir una trampa.
- Al tomar el usuario una decisión.
- Al terminar una fase o un ciclo de trabajo.
- Cuando quedan menos del 10% de tokens, o el usuario dice "handoff", "cierre", "traspaso", "resumen de sesión" o "exportar contexto": genera además el JSON.

### 3.3 Formato de cada lección

Cada lección dice **qué**, **cómo se sabe** y **cómo aplicarlo**:

- ✅ **Verificado:** hecho + evidencia (probado, medido, visto en el código o la respuesta). Ej.: "Los nodos `set` son carpetas con lecciones dentro; `?md=<idSet>` da HTTP 400 (probado en 30 cursos)".
- 🔁 **Corregido:** lo que se creía antes, lo que es en realidad y cómo se descubrió. **Reemplaza el dato equivocado en el archivo**; no lo dejes al lado del correcto.
- ❓ **No sabemos:** la pregunta, por qué importa y cómo averiguarlo (la prueba más barata).
- ⚠️ **Supuesto sin verificar:** se usa, pero nadie lo comprobó. El siguiente agente debe comprobarlo antes de depender de él.
- 🚧 **Pendiente:** tarea, responsable (agente o usuario), qué la bloquea y próximo paso concreto.

### 3.4 Estructura del JSON de handoff (v2.0)

```json
{
  "handoff": {
    "version": "2.0",
    "fecha": "YYYY-MM-DD HH:MM (zona horaria)",
    "proyecto": "nombre y ruta",
    "archivo_contexto": "ruta al CLAUDE.md/AGENTS.md con el detalle durable",
    "resumen_ejecutivo": "1-3 oraciones: qué se hizo, en qué estado quedó, qué sigue",
    "objetivo_principal": "lo que el usuario busca lograr (con sus palabras si fue corregido)",
    "lo_que_sabemos": [
      { "hecho": "...", "evidencia": "cómo se comprobó" }
    ],
    "correcciones": [
      { "antes_se_creia": "...", "en_realidad": "...", "como_se_supo": "..." }
    ],
    "lo_que_no_sabemos": [
      { "pregunta": "...", "por_que_importa": "...", "como_averiguarlo": "..." }
    ],
    "supuestos_sin_verificar": ["..."],
    "decisiones_del_usuario": [
      { "fecha": "YYYY-MM-DD", "decision": "...", "motivo": "..." }
    ],
    "pendientes": [
      {
        "tarea": "...",
        "estado": "en_progreso | pendiente | bloqueada",
        "responsable": "agente | usuario",
        "bloqueo": "qué falta (si aplica)",
        "proximo_paso": "acción concreta"
      }
    ],
    "preguntas_al_usuario": ["decisiones que solo el usuario puede tomar"],
    "como_trabajar": [
      { "accion": "qué hace", "comando_o_ruta": "cómo se ejecuta" }
    ],
    "errores_a_evitar": ["trampas ya pisadas y cómo esquivarlas"],
    "archivos_relevantes": [
      { "path": "ruta/archivo", "rol": "para qué sirve", "vigente": true }
    ],
    "instrucciones_siguiente_agente": "qué leer primero, qué verificar y por dónde seguir"
  }
}
```

Omite los campos vacíos. Mantén cada entrada en una línea: el JSON debe caber en un mensaje.

### 3.5 Informar al usuario

Al traspasar, muestra un resumen corto en lenguaje simple:
- **Lo que sé:** 3-5 puntos clave.
- **Lo que no sé:** dudas abiertas y supuestos sin verificar.
- **Lo que queda pendiente:** quién lo hace y qué lo bloquea.
- **Qué necesito de ti:** las preguntas al usuario, si hay.
- Dónde quedó guardado (archivo y/o JSON).

### 3.6 Cómo recibir un handoff

Cuando el usuario pegue un JSON de handoff, o al empezar a trabajar en un proyecto con archivo de contexto:
1. Lee el JSON y el archivo de contexto. Lee solo lo necesario: no abras datos masivos ni credenciales.
2. **Verifica antes de confiar:** comprueba con la prueba más barata los supuestos sin verificar y los hechos críticos de los que depende el siguiente paso. Si algo no se cumple, corrígelo en el archivo (🔁) y avisa.
3. No rehagas lo verificado ni reescribas herramientas que ya funcionan: úsalas.
4. Confirma en 3-4 líneas: "Retomando [proyecto] del [fecha]. Objetivo: ... Siguiente paso: ... Dudas abiertas: ...".
5. Plantea las preguntas al usuario pendientes antes de avanzar en lo que dependa de ellas.
6. Continúa sin pedir que el usuario re-explique lo que ya está en el handoff.

### 3.7 Reglas

- **Nunca** incluyas secretos en el handoff ni en el archivo de contexto: contraseñas, tokens, cookies, contenido de `.env`. Indica solo dónde están ("credenciales en `.env`").
- Fechas absolutas (`2026-11-28`), nunca "ayer" o "la semana pasada".
- Cada dato en un solo lugar: el JSON apunta al archivo; el archivo no copia el código.
- Si un dato del archivo resulta falso, se **corrige**, no se agrega otro encima.

## 4. Monitoreo de consumo

- Si ves un indicador de tokens restantes (`<total_tokens>` en system reminders), calcula el porcentaje usado.
- Al llegar al ~90% de consumo, avisa: "Estamos cerca del límite. ¿Genero el handoff ahora?"
- Si el usuario dice sí, genera el handoff inmediatamente (sección 3).

## 5. Higiene de contexto

- **Outputs largos a archivos:** si un output supera 200 líneas, escríbelo en un archivo scratch en vez de imprimirlo en el chat.
- **Compresión de output:** cuando un agente retorne resultados, resume lo esencial antes de pasarlo al contexto principal. Ahorro estimado: 60-90%.
- **Prompt caching:** para operaciones repetitivas sobre el mismo archivo o contexto, referencia resultados previos en vez de re-leer. Ahorro estimado: hasta 90%.
- **Datos masivos fuera del contexto:** no leas JSON grandes, HTML de páginas ni logs completos; usa scripts o `grep` que impriman solo resúmenes.
- **Descripciones de skills:** mantén las descripciones de skills bajo 250 caracteres para minimizar overhead en el system prompt.

## Notas

- Esta skill NO desactiva la profundidad cuando el usuario la pide explícitamente ("explícame en detalle", "dame todo").
- Si el usuario pide respuestas largas, respeta eso por encima de la regla de brevedad.
- El handoff JSON funciona en claude.ai web, app móvil, Claude Code y otras herramientas de IA.
- Los handoff v1.0 siguen siendo válidos al recibirlos: trata sus "supuestos" como ⚠️ sin verificar.
