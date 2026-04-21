# Documentacion Linear Sync — Indice

## Para desarrolladores

| Archivo | Que es | Cuando leerlo |
|---------|--------|---------------|
| **MANUAL_DEV.md** | Manual completo del dev: git, commits, horas, Linear, beads | Al incorporarte al equipo. Referencia diaria |
| **AGENT_TEMPLATE.md** | Reglas compactas para copiar a cada repo como `CLAUDE.md` | Al configurar un repo nuevo para agentes IA |
| **DIAGRAMA_FLUJO_AGENTES.md** | Diagrama visual del flujo completo: lead → workers → Linear → Odoo | Para entender como se conecta todo de un vistazo |

## Para managers / admins

| Archivo | Que es | Cuando leerlo |
|---------|--------|---------------|
| **MANUAL_MANAGER.md** | Manual del manager: aprobar timesheets, configurar mapeos, onboarding de devs | Al empezar a usar el sistema. Referencia para aprobaciones |

## Para agentes IA (system prompts)

| Archivo | Que es | Donde va |
|---------|--------|----------|
| **lead-agent.md** | System prompt del agente @lead: planifica, crea issues en beads + Linear, despacha workers | `~/.config/opencode/agents/lead-agent.md` |
| **worker.md** | System prompt del agente @worker: implementa, commitea con identifier de Linear, cierra en beads | `~/.config/opencode/agents/worker.md` |

## Flujo rapido

```
1. Dev nuevo → leer MANUAL_DEV.md
2. Manager nuevo → leer MANUAL_MANAGER.md
3. Configurar repo → copiar AGENT_TEMPLATE.md como CLAUDE.md en la raiz
4. Configurar agentes IA → copiar lead-agent.md y worker.md a ~/.config/opencode/agents/
5. Dudas sobre el flujo → ver DIAGRAMA_FLUJO_AGENTES.md
```
