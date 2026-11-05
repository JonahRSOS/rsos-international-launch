# OpenJarvis → Torre de Control y Orquestador

**Handoff de investigación** · 5 nov 2026 · preparado para la sesión que construye la Torre de Control y el orquestador
**Dueño del proyecto:** Jonathan Misrahi (jmisrahi@rapidsos.com)

> **Cómo leer este documento.** Cada afirmación lleva su nivel de evidencia:
> - **[CÓDIGO]**: lo leí en el código fuente de OpenJarvis (commit `324c9c3`, 4 nov 2026).
> - **[DOCS]**: está en el README o en `docs/` del repo, pero no lo ejecuté.
> - **[OM2]**: sale de la memoria organizacional (Coworker/OM2): reuniones, docs y Slack.
> - **[INFERENCIA]**: es mi lectura o recomendación, no un hecho.
>
> **No instalé ni ejecuté OpenJarvis.** Todo lo que sigue sale de leer el código y la documentación.

---

## 0. TL;DR

1. **"Open Jarvis" no es un skill interno.** No existe en Beacon (busqué "open jarvis", "jarvis" y "control tower orchestrator") ni entre los skills de claude.ai. Es **OpenJarvis**, un framework open source de Stanford (Hazy Research + Scaling Intelligence Lab, Apache 2.0) para armar agentes personales que corren en tu máquina.
2. **El código trae mucho más de lo que dice el README:** cliente y servidor **MCP**, conector y canal de **Slack**, un agente que corre **Claude Code** (Claude Agent SDK) como subagente, **voz** (Whisper/Deepgram + varios TTS), scheduler persistente, motor de **workflows en DAG**, protocolo **A2A**, sandbox y una capa de seguridad bastante completa. [CÓDIGO]
3. **Encaja casi uno a uno con el concepto:** `orchestrator` es el orquestador, `monitor_operative`/`operative` es la Torre de Control, `morning_digest` es el brief diario por voz y `proactive_agent` resuelve con niveles de aprobación. Estos niveles son casi los mismos T1/T2/T3 de autoridad de *Cómo nos organizamos*. [CÓDIGO + INFERENCIA]
4. **Lo que falta en RapidSOS:** no conecta de forma nativa con Jira, Asana, Linear, Nestr ni Salesforce. **Sí puede llegar a todo eso por MCP** si le enchufamos el MCP de Coworker/OM2, que ya unifica esas fuentes. Falta verificar que la autenticación del MCP de Coworker funcione desde un cliente que no es Claude. [INFERENCIA, falta verificar]
5. **Recomendación:** hacer un **prototipo híbrido acotado**. OpenJarvis como runtime local (voz, scheduler, monitor) y Coworker MCP como fuente de verdad, con Claude como motor vía `ClaudeCodeAgent` o el engine cloud. **Requisito previo:** pasar una revisión de seguridad. Si la revisión no pasa, seguimos con el plan B: Claude Code, skills en Beacon y tareas programadas, usando OpenJarvis solo como plano de arquitectura.

---

## 1. Contexto del proyecto (lo que ya se sabe) [OM2]

| Fecha | Fuente | Qué se dijo |
|---|---|---|
| 24 jul 2026 | Reunión con Martin Vejmelka | Jonathan le compartió un video explicativo de Power Shift ("a signal arrives…"). Martin quiere reconectar para explorar una conexión **"estilo federación"** entre el trabajo agéntico y la gobernanza en Nestr del equipo LATAM y su iniciativa de *AI information routing / cyber brain*. Quedó sin fecha. |
| 22 oct 2026 | Reunión *I+D – Discussion* ([doc](https://docs.google.com/document/d/1PCVZstq8TzznQsCYsK7siRhDrNo2kzWSTqrxxKBeF8c/edit)) | Jonathan ya tenía una **primera versión del orquestador ("Powershift artefact")**. Quedó a cargo de una **propuesta más sólida del orquestador / control tower**. El objetivo: coordinar el trabajo, ordenar sesiones y que no se caigan cosas ("muchas ventanas abiertas a la vez"). En paralelo sigue con la **capa de traducción de OKR/estrategia** y la priorización en Matref. |
| 4 nov 2026 | 1:1 Jonathan ↔ Daniel Malamed | Describió el proyecto como **un orquestador por voz "tipo Jarvis" + Power Shift + Torre de Control**, que arranca por la productividad personal y busca **juntar las tareas abiertas dispersas**. Está **corriendo pruebas antes de definir el alcance**. "Si funciona es muy valioso para manejar la complejidad, pero hacen falta recursos de desarrollo." |
| 4 nov 2026 | ídem: follow-ups | **Jonathan:** seguir con el prototipo y hacerle una demo a Daniel cuando esté estable. **Daniel le pidió un roadmap para presentarle a José.** **Dylan** pidió más foco en las bases de plataforma e IA. Daniel arma el roadmap operativo 2027 para diciembre. |
| 4 nov 2026 | ídem: decisión | **Matref es de Fabi.** Todo piloto o pedido nuevo entra por el mecanismo oficial; si no, no se mapea ni se prioriza. *(La Torre de Control debería respetar esta regla de entrada.)* |
| jun 2026 | Deck *Cómo nos organizamos* (este repo, `index.html`) | El trabajo vive en **Nestr** ("si no está en Nestr, no existe operativamente"). Los **gaps** son "lucecitas en el tablero del avión". Hay tres niveles de autoridad: **T1** (en tu rol y sin afectar a otro: ejecutás), **T2** (afecta a otro: proponés, pedís input y decidís vos), **T3** (afecta a todo el equipo: va a gobernanza). Prioridad: pedidos entrantes, después meetings, después trabajo propio. |
| jul 2026 | Antecedentes de voz (hackatón autocapacitación) | Ya se validó con Jonathan una **arquitectura de voz híbrida: local + LLM enchufable**. "Claude no acepta audio nativo", así que hace falta STT antes. *(Relevante para la capa de voz.)* |

**Nombres que aparecen distintos en las transcripciones:** "Power Shift", "Powershift" y "Photoshift" son lo mismo; "Matref" y "Materef" también.

---

## 2. Qué es OpenJarvis

- **Repo:** https://github.com/open-jarvis/OpenJarvis (Apache 2.0). Unas 13,2k estrellas, 3,2k forks, último commit el 4 nov 2026. Es un proyecto activo. [DOCS/CÓDIGO]
- **Paper:** arXiv [2605.17172](https://arxiv.org/abs/2605.17172), *OpenJarvis: Personal AI, On Personal Devices* (Saad-Falcon, Narayan, … Ré, Mirhoseini). Forma parte de la iniciativa *Intelligence Per Watt*. [DOCS]
- **Filosofía:** primero local. Modelos locales por defecto (Ollama) y nube solo cuando hace falta. Mide energía, FLOPs, latencia y costo junto con la precisión. Aprende de las trazas locales. [DOCS]
- **Stack:** Python 3.10+ (`src/openjarvis`), extensión en Rust, frontend web (Node 22+), app de escritorio en Tauri, Docker para deploy. [CÓDIGO]
- **Instalación:** `curl -fsSL https://open-jarvis.github.io/OpenJarvis/install.sh | bash` (macOS/Linux/WSL2). En Windows nativo, `irm …/install.ps1 | iex`. También hay instaladores `.exe/.dmg/.deb/.rpm/.AppImage`. [DOCS]
- **Comandos principales:** `jarvis`, `jarvis gui`, `jarvis init --preset <x>`, `jarvis doctor`, `jarvis connect gdrive`, `jarvis digest --fresh`, `jarvis skill install|sync`, `jarvis optimize skills --policy dspy` y `jarvis bench skills`. [DOCS]

---

## 3. Inventario técnico verificado en código [CÓDIGO]

### 3.1 Agentes (`src/openjarvis/agents/`)

| Agente | Modo | Qué hace | Relevancia para Torre de Control |
|---|---|---|---|
| `orchestrator` | A demanda | Loop de varios turnos con tool-calling. Tiene un modo `function_calling` (formato OpenAI) y otro `structured` (THOUGHT/TOOL/INPUT/FINAL_ANSWER, el que usan para entrenar con SFT/GRPO). | **Núcleo del orquestador** |
| `monitor_operative` | Continuo | Agente de largo plazo con 4 estrategias configurables: extracción a memoria, compresión de observaciones, estrategia de recuperación y descomposición de tareas. Guarda estado entre sesiones. | **Núcleo de la Torre de Control** (vigilar y recordar) |
| `operative` | Continuo | Agente persistente y autónomo con manejo de estado. | Alternativa más simple al monitor |
| `proactive_agent` | Cron (5am por defecto) | Carga `USER.md` y `MEMORY.md`, junta lo que entró durante la noche en las fuentes conectadas, clasifica cada ítem y **propone acciones por nivel**: TRIVIAL o `always_approve` se ejecutan solas, `always_deny` se descarta y **el resto queda pendiente con notificación**. | **Calza con T1/T2/T3.** Es el patrón de "procesar gaps" con aprobación humana |
| `morning_digest` | Programado | Brief diario de mail, calendario, salud y noticias, **con audio TTS**. | El "Jarvis" de la mañana |
| `deep_research` | A demanda | Investigación multi-hop con citas, sobre la web y documentos locales. | Preparar reuniones y briefs |
| `claude_code` | A demanda | **Envuelve el Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk`) con un subprocess de Node. La inferencia la hace Claude, no el engine local. | **Puente directo a Claude/Claude Code** |
| `opencode`, `openhands`, `native_openhands` | A demanda | Agentes de código (CodeAct, ejecutan Python). | Secundario |
| `native_react`, `simple`, `rlm`, `research_loop`, `channel_agent` | Varios | ReAct, chat simple, RLM, loops de investigación y un agente atado a un canal de mensajería. | `channel_agent` sirve para manejarlo desde Slack o WhatsApp |
| `hybrid/` | — | Modelo local y modelo cloud combinados. | Para decidir qué queda local y qué va a la nube |

Además hay un `loop_guard.py`, que corta loops de agentes, y un `manager.py`, que maneja agentes desde el servidor.

### 3.2 Motores de inferencia (`engine/`)
`ollama`, `litellm`, `cloud` (con modelos de **Anthropic**: el código lista `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-haiku-4-5` y versiones anteriores; **la lista está desactualizada** respecto a los modelos actuales, pero `litellm` y `openai_compat` deberían cubrir los nuevos, falta verificar), `openai_compat_engines`, `nim`, `gemma_cpp`, `apple_fm` y `multi`, que combina varios.

### 3.3 MCP (`mcp/`, `tools/mcp_adapter.py`)
- **Cliente MCP** con transportes `stdio`, `SSE`, `StreamableHTTP` e `InProcess`. **Servidor MCP** para exponer las herramientas de OpenJarvis.
- Se configura en `config.toml`, sección `[tools.mcp]`, ya sea con JSON inline o con un archivo `mcp-servers.json` aparte. Cada servidor lleva `name` + `url` (HTTP) o `command` + `args` (stdio). Si un servidor está caído no se rompen los demás. (Ver `docs/user-guide/mcp-external-servers.md`.)
- **Consecuencia:** podría consumir **Coworker/OM2, Atlassian (Jira/Confluence), Slack, Google, Datadog, Beacon**, o cualquier MCP que tengamos, **si la autenticación lo permite** (ver §7).

### 3.4 Conectores de datos (`connectors/`, para indexar y buscar)
Gmail (API e IMAP), Google Calendar, Contacts, Drive, **Google Tasks**, Outlook, **Slack** (token de **usuario** `xoxp-`; rechaza tokens de bot para poder ver DMs), Notion, Obsidian, Granola (notas de reuniones), GitHub notifications, Dropbox, iMessage, WhatsApp, Apple (Calendar, Contacts, Notes, Health, Music), Oura, Strava, Spotify, clima, noticias por RSS y HackerNews. Incluye `hybrid_search`, `embedding_store`, `chunker` y `sync_engine`.
**No tiene conectores nativos de:** Jira, Asana, Linear, Salesforce, Nestr, Zendesk ni Gong. Esos tendrían que entrar por MCP.

### 3.5 Canales de mensajería (`channels/`, para hablar con el agente)
**Slack** (y un `slack_daemon`), **Teams**, **Google Chat**, **WhatsApp**, Telegram, email/Gmail, Twilio SMS, Discord, Signal, Matrix, Mattermost, webchat, webhook y otros 20.
→ Se puede pedir algo a la Torre de Control desde Slack o WhatsApp y recibir alertas ahí mismo.

### 3.6 Voz (`speech/`)
- **STT:** `faster_whisper` (local), `openai_whisper` y `deepgram`.
- **TTS:** `kokoro` (local), `openai_tts`, `elevenlabs` y `cartesia`.
- `voice_io.py` y `cli/_voice_chat.py` dan chat por voz desde la CLI.
→ Ya cubre la arquitectura de voz híbrida que se había validado en julio (STT local y después el LLM).

### 3.7 Orquestación y ejecución
- **Scheduler** (`scheduler/`): tareas `once`, `interval` y `cron`, **guardadas en SQLite** (sobreviven reinicios). Un daemon revisa cada 60 s si hay algo pendiente. Para cron completo hace falta `croniter`.
- **Workflows** (`workflow/`): un `WorkflowEngine` que ejecuta grafos DAG (`builder`, `graph`, `loader`). Sirve para definir procesos de varios pasos de forma declarativa.
- **Operators** (`operators/`): agentes empaquetados y gestionados.
- **Daemon/gateway** (`daemon/`): servicio de fondo y manejo de sesiones.
- **A2A** (`a2a/`): protocolo agente a agente que expone `/.well-known/agent.json` y `/a2a/tasks`. → **Viene bien para la "federación" que propuso Martin Vejmelka.**
- **Servidor API** (`server/`): API local más frontend (`jarvis gui`, `jarvis serve`).

### 3.8 Memoria y sesiones
`memory/` (extractor, service, store), `sessions/` (con compresión), `tools/memory_manage.py` y `user_profile_manage.py`. Usa archivos `USER.md` y `MEMORY.md` como contexto de comportamiento.

### 3.9 Skills (`skills/`)
Siguen el estándar **agentskills.io** (formato `SKILL.md`, **compatible con los skills de Claude y Beacon**). Trae importador desde Hermes (unos 150), OpenClaw (unos 13.700) y cualquier repo de GitHub. Tiene `skills/security.py` (escáner), dependencias, overlay y optimización con DSPy a partir de las trazas.

### 3.10 Seguridad (`security/`, `sandbox/`)
`guardrails`, `injection_scanner` (contra prompt injection), `credential_stripper`, `taint` (seguimiento de datos contaminados), `data_boundary_audit` (escaneo de fronteras de datos), `capabilities`, `file_policy`, `ssrf`, `rate_limiter`, `audit`, `signing` y `subprocess_sandbox`. El sandbox usa WASM y Docker y tiene `mount_security`. Además, `tools/approval_store.py` guarda las aprobaciones humanas.
→ **El diseño es serio, pero no hay auditoría externa. Esto no reemplaza la revisión de seguridad de RapidSOS.**

### 3.11 Telemetría (`analytics/`, `docs/telemetry.md`)
Envía analítica de uso a **PostHog**, pero **solo si das consentimiento**. En instalaciones desatendidas queda apagada, y las configs sin ese valor también quedan en *off*. Según la documentación **nunca manda contenido de chat**, solo conteos, tiempos y nombres de funciones. Retención: 365 días.
→ **Instalar con `--no-analytics`** y verificar `analytics.enabled = false`.

---

## 4. Cómo se mapea a Torre de Control y orquestador [INFERENCIA]

| Necesidad (según OM2) | Pieza de OpenJarvis | Cómo se usaría | Prioridad |
|---|---|---|---|
| Juntar las tareas abiertas dispersas | Cliente MCP + MCP de Coworker/OM2 (y, si hace falta, Atlassian o Slack) | El monitor consulta OM2 ("pendientes de Jonathan", "menciones sin responder", "follow-ups vencidos") en vez de reimplementar un conector por fuente | **P0** |
| Torre de Control: que no se caigan cosas | `monitor_operative` + `scheduler` | Corre cada X horas, compara contra su memoria, detecta gaps (vencidos, sin dueño, sin registrar en Nestr) y alerta | **P0** |
| Procesar gaps según la autoridad (T1/T2/T3) | `proactive_agent` + `approval_store` | Mapear los niveles: **T1 = TRIVIAL/`always_approve`** (lo hace solo), **T2 = pendiente con notificación** (propone y vos decidís), **T3 = nunca se ejecuta y se deriva a gobernanza o a Matref** | **P0** |
| Orquestador ("ordenar sesiones", muchas ventanas) | `orchestrator` + `claude_code` + `workflow` | El orquestador decide qué hacer y delega el trabajo pesado en Claude Code o en workflows DAG | P1 |
| "Tipo Jarvis", por voz | `speech/` (faster-whisper + kokoro locales) + `_voice_chat` | Hablarle desde la PC; el brief matinal se escucha | P1 |
| Brief diario | `morning_digest` | Agenda + pendientes de OM2 + alertas de la Torre, en audio | P1 |
| Hablarle desde el celular o Slack | `channels/slack`, `whatsapp`, `teams` | Pedir estado, recibir alertas y aprobar acciones T2 | P2 |
| Federación con otros equipos (Martin) | `a2a/` | Exponer la Torre como agente A2A para que otros agentes la consulten | P3 |
| Respetar la regla de Matref | Skill propio + workflow | Si detecta un pedido o piloto nuevo, lo deriva al intake oficial de Matref y no lo prioriza por su cuenta | P1 |
| Bases de plataforma e IA (pedido de Dylan) | Skills en formato agentskills.io | Escribir los skills una vez y usarlos en OpenJarvis, Claude Code y Beacon | P1 |

---

## 5. Opciones de arquitectura

### Opción A: OpenJarvis como plataforma base
- **A favor:** trae casi todo hecho (voz, scheduler, monitor, canales, MCP, seguridad); es local; tiene una comunidad activa.
- **En contra:** es un framework externo y grande (unos 30 subsistemas), con curva de aprendizaje y dependencia de un proyecto de investigación. Los modelos locales rinden menos que Claude en razonamiento largo. Tiene que pasar la revisión de seguridad.

### Opción B: stack actual de RapidSOS, con OpenJarvis solo como referencia
Claude Code + skills en Beacon + Coworker MCP + tareas programadas o loops + artefactos para el tablero.
- **A favor:** ya está aprobado e integrado con todas las fuentes, sin infraestructura nueva.
- **En contra:** no trae voz local, el monitor continuo y la memoria persistente hay que armarlos, y menos portable a otras plataformas.

### Opción C: híbrido (recomendada para prototipar) ✅
- **Runtime local:** OpenJarvis (scheduler, `monitor_operative`, `proactive_agent`, voz, canal de Slack).
- **Cerebro:** Claude, vía engine `cloud`/`litellm` o `ClaudeCodeAgent`. Los modelos locales quedan para tareas triviales y STT/TTS.
- **Datos:** **Coworker/OM2 por MCP** como fuente de verdad; Nestr se suma cuando haya API o MCP.
- **Lógica de negocio:** **skills en formato agentskills.io**, versionados en Beacon. Si OpenJarvis no prende, se reutilizan tal cual en la opción B.
- **Salida rápida:** si la revisión de seguridad o la prueba de autenticación con MCP fallan, pasamos a B sin perder los skills.

---

## 6. Riesgos y cuidados

| Riesgo | Mitigación |
|---|---|
| Se instala con `curl \| bash` desde un dominio externo | Instalar desde el repo clonado en un commit fijo, revisar `install.sh` antes y usar una máquina o VM de prueba |
| Datos de RapidSOS (Slack, mail, OM2) quedan en un índice local | Revisión de seguridad interna. Limitar los conectores a lo mínimo. Usar `data_boundary_audit`. Cifrar el disco |
| Telemetría hacia PostHog | `--no-analytics` y verificar en `config.toml` |
| Prompt injection desde mails o Slack que dispare acciones | Mantener todo en T2 (aprobación humana) al principio y activar `injection_scanner` y `taint`. Nada de escritura automática fuera de T1 |
| Tokens de usuario de Slack (`xoxp-`) guardados localmente | Preferir el MCP de Slack o Coworker en lugar del conector nativo |
| La lista de modelos de Claude en el código está vieja | Usar `litellm` o configurar el ID del modelo a mano; verificarlo |
| Mucha superficie y proyecto de investigación (puede cambiar rápido) | Fijar la versión y usar solo los subsistemas que hacen falta |
| Alcance: falta capacidad de desarrollo (lo dijo Jonathan el 4/11) | Empezar personal, P0 en 2 semanas, y demo a Daniel antes de pedir recursos |
| Choque con la regla de Matref | La Torre **no prioriza pilotos**: los deriva a Matref |

---

## 7. Lo que falta recopilar (checklist para la próxima sesión)

### 7.1 Del propio proyecto
- [ ] **Estado actual del prototipo "Powershift artefact"**: dónde vive (repo, artefacto o local), qué hace, qué stack usa y qué pruebas se hicieron (en el 1:1 del 4/11 Jonathan dijo que estaba "corriendo pruebas"). *Preguntarle a Jonathan.*
- [ ] **Doc del I+D del 22/10** ([link](https://docs.google.com/document/d/1PCVZstq8TzznQsCYsK7siRhDrNo2kzWSTqrxxKBeF8c/edit)): leerlo completo y extraer requisitos y expectativas del equipo.
- [ ] **Video explicativo de Power Shift** que se le mandó a Martin Vejmelka (jul 2026), con el modelo "signal → attention → …": conseguir el link o la transcripción.
- [ ] **Capa de traducción de OKR/estrategia**: cómo se conecta con la Torre.
- [ ] **Qué espera Daniel del roadmap para José**: formato, horizonte, si va dentro del roadmap operativo 2027 de diciembre.
- [ ] **Qué entiende Dylan por "bases de plataforma e IA"**: ¿se refiere a esto o a otra cosa?
- [ ] **Definir el alcance de la v0**: ¿solo personal, o también el equipo internacional (Memo, Fabi, Adrián, Cristian, Damiano)?

### 7.2 Integraciones (bloqueantes técnicos)
- [ ] **¿El MCP de Coworker/OM2 acepta un cliente que no sea Claude?** Endpoint, tipo de autenticación (OAuth o token) y si OpenJarvis puede pasar esos headers. *Es el bloqueante principal de la opción C.*
- [ ] **Nestr:** ¿tiene API, webhooks o MCP? Si el trabajo "no existe si no está en Nestr", la Torre tiene que leer y escribir ahí.
- [ ] **Matref:** ¿dónde vive el intake (Jira, form, Asana)? ¿Cómo se carga un pedido de forma programática?
- [ ] **Credenciales de Claude:** ¿hay API key de la org para uso local o tiene que ir por Claude Code / Agent SDK con la cuenta corporativa? ¿Qué modelos están habilitados?

### 7.3 Seguridad y compliance
- [ ] **Revisión de seguridad interna** para correr un framework OSS local con datos de la empresa. Buscar en Beacon un skill o guideline de *security review* y quién aprueba (IT/Security).
- [ ] **Política de datos:** qué fuentes se pueden indexar localmente (¿Slack DMs? ¿mail?).
- [ ] Revisar `install.sh` y `docs/user-guide/security.md`, `system-access.md` y `data-boundary-scan.md` del repo.

### 7.4 Verificaciones sobre OpenJarvis que no pude hacer
- [ ] **El sitio de docs (`open-jarvis.github.io`) estaba bloqueado por la red de esta sesión.** Para leerlo hay que permitir ese dominio en la configuración de red del entorno, o leer `docs/` del repo, que tiene el mismo contenido en Markdown.
- [ ] **No instalé ni ejecuté nada.** Falta probar: instalación con `--no-analytics`, `jarvis doctor`, un servidor MCP externo (por ejemplo Coworker), `ClaudeCodeAgent` con credenciales corporativas, voz local en la máquina de Jonathan (Windows: `C:\Users\jmrso`, vía WSL2 o nativo) y `proactive_agent` en modo de solo propuestas.
- [ ] Confirmar que el engine `cloud`/`litellm` soporta los modelos actuales de Claude.
- [ ] Leer `docs/architecture/overview.md`, `agents.md`, `memory.md` y `security.md` y los user-guides `scheduled-monitor.md`, `scheduler.md`, `channels-and-connectors.md` y `mcp-external-servers.md` completos.
- [ ] Ver el roadmap público y los issues abiertos (61) por bugs que afecten al scheduler, al monitor o a MCP.

---

## 8. Preguntas abiertas para decidir (que decida Jonathan)
1. ¿v0 personal y después equipo, o equipo desde el inicio?
2. ¿Hace falta voz en la v0 o alcanza con texto y Slack?
3. ¿Opción C (híbrido con OpenJarvis) o directo a la B (todo en el stack actual)?
4. ¿Qué acciones son T1, las que la Torre ejecuta sola? Propuesta inicial: **ninguna**; arrancar con todo en modo propuesta (T2).
5. ¿Dónde se muestra la Torre? ¿Brief por voz, Slack, un artefacto o dashboard, o Nestr?

---

## 9. Próximos pasos sugeridos para la sesión
1. **Día 1:** resolver §7.2 (autenticación del MCP de Coworker con un cliente externo, y Nestr). Si Coworker no funciona fuera de Claude, cae la opción C y vamos a la B.
2. **Día 1–2:** pedir la revisión de seguridad (§7.3) en paralelo.
3. **Semana 1:** escribir **3 skills en formato agentskills.io**, que sirven en las dos opciones:
   - `torre-pendientes`: consulta OM2 y devuelve los pendientes de Jonathan (vencidos, sin dueño, sin registrar en Nestr).
   - `torre-gaps`: clasifica cada ítem en T1, T2 o T3 y propone la acción (T3 va a gobernanza y los pilotos nuevos van a Matref).
   - `torre-brief`: arma el brief diario, en texto o en voz.
4. **Semana 2:** correrlos con el scheduler (de OpenJarvis o de Claude) en modo de **solo propuestas**, medir los falsos positivos y hacer la demo a Daniel.
5. **Después:** armar el roadmap para José con fases (personal → equipo internacional → plataforma/federación A2A).

---

## 10. Fuentes
- Repo oficial: https://github.com/open-jarvis/OpenJarvis (commit `324c9c3`, 4 nov 2026). Leí el README y estos módulos de `src/openjarvis/`: `agents`, `engine`, `mcp`, `connectors`, `channels`, `speech`, `scheduler`, `workflow`, `security`, `sandbox`, `a2a` y `analytics`. También `docs/telemetry.md`, `docs/user-guide/mcp-external-servers.md` y `docs/user-guide/scheduler.md`.
- Paper: https://arxiv.org/abs/2605.17172
- Forks y paquetes (no oficiales, solo como referencia cruzada): [peacebaba/OpenJarvis](https://github.com/peacebaba/OpenJarvis) · [GuruNet/OpenJarvis](https://github.com/GuruNet/OpenJarvis) · [rposull/OpenJarvis](https://github.com/rposull/OpenJarvis) · [PyPI OpenJarvis](https://pypi.org/project/OpenJarvis/1.0.3.dev721/) · [PyPI OpenJarvisAI](https://pypi.org/project/OpenJarvisAI)
- Coworker/OM2: 1:1 Jonathan ↔ Daniel (4 nov 2026); *I+D – Discussion* (22 oct 2026); reunión con Martin Vejmelka (24 jul 2026); docs de la hackatón de autocapacitación (jul 2026).
- Beacon: búsquedas "open jarvis", "jarvis" y "control tower orchestrator agents", sin resultados para OpenJarvis.
- Este repo: `index.html`, el deck *Cómo nos organizamos* (roles, Nestr, T1/T2/T3, gaps).
