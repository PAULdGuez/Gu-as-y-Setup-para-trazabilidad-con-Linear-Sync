# Diagrama de Flujo — Lead + Workers + Linear + beads

## Flujo completo de un Epic

```
  USUARIO
     │
     │ "Necesito feature X"
     ▼
┌─────────────────────────────────────────────────────────────┐
│  @lead                                                       │
│                                                              │
│  1. PLANIFICAR EN BEADS                                      │
│     bd create "Epic: feature X" → itgoji-abc                 │
│     bd create "task 1" --parent itgoji-abc → itgoji-abc.1    │
│     bd create "task 2" --parent itgoji-abc → itgoji-abc.2    │
│     git commit -m "beads: plan itgoji-abc"                   │
│     ⚠ NO hacer push todavía                                  │
│                                                              │
│  2. PREGUNTAR AL USUARIO                                     │
│     "¿Despacho workers? Primero creo las issues en Linear,   │
│      extraigo los identifiers y procedo."                    │
│     ⏸ ESPERA aprobación                                      │
│                                                              │
│  3. CREAR EN LINEAR (uno por uno, extraer identifier)        │
│     mcp: create issue "Epic" → Linear retorna GOJ-100        │
│     mcp: create sub-issue "task 1" → Linear retorna GOJ-101  │
│     mcp: create sub-issue "task 2" → Linear retorna GOJ-102  │
│     ⚠ Los identifiers los ASIGNA Linear, no se inventan      │
│     bd label add itgoji-abc linear:GOJ-100                   │
│     bd label add itgoji-abc.1 linear:GOJ-101                 │
│     bd label add itgoji-abc.2 linear:GOJ-102                 │
│                                                              │
│  4. EPIC START (sin push)                                    │
│     git commit --allow-empty "epic: start [GOJ-100]"         │
│     ⚠ NO hacer push — se hará al final con epic: done        │
│                                                              │
│  5. DESPACHAR WORKERS                                        │
│     @worker bd issue itgoji-abc.1, Linear: GOJ-101           │
│     @worker bd issue itgoji-abc.2, Linear: GOJ-102           │
└──────────────┬──────────────────────────┬────────────────────┘
               │                          │
               ▼                          ▼
┌──────────────────────┐   ┌──────────────────────┐
│  @worker 1            │   │  @worker 2            │
│                       │   │                       │
│  bd show itgoji-abc.1 │   │  bd show itgoji-abc.2 │
│  Lee spec + GOJ-101   │   │  Lee spec + GOJ-102   │
│  (identifier de Linear│   │  (identifier de Linear│
│   NO inventado)       │   │   NO inventado)       │
│                       │   │                       │
│  Implementa           │   │  Implementa           │
│  Verifica             │   │  Verifica             │
│                       │   │                       │
│  git commit -m        │   │  git commit -m        │
│  "feat: X [GOJ-101]"  │   │  "feat: Y [GOJ-102]"  │
│                       │   │                       │
│  bd close itgoji-abc.1│   │  bd close itgoji-abc.2│
│                       │   │                       │
│  ⚠ NO toca Linear     │   │  ⚠ NO toca Linear     │
│  ⚠ NO hace git push   │   │  ⚠ NO hace git push   │
└──────────┬─────────────┘   └──────────┬─────────────┘
           │                            │
           └────────────┬───────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│  @lead — INTEGRAR                                            │
│                                                              │
│  6. VERIFICAR                                                │
│     git status, revisar cambios                              │
│     git add -A && git commit -m "batch 1: feature X"         │
│                                                              │
│  7. CERRAR SUB-ISSUES EN LINEAR                              │
│     mcp: update GOJ-101 → Done                               │
│     mcp: update GOJ-102 → Done                               │
│                                                              │
│  8. EPIC DONE                                                │
│     git commit --allow-empty "epic: done [GOJ-100]"          │
│                                                              │
│  9. CERRAR EPIC EN LINEAR                                    │
│     mcp: update GOJ-100 → Done                               │
│                                                              │
│  10. CERRAR EN BEADS                                         │
│      bd close itgoji-abc                                     │
│      bd sync && git commit "beads: close itgoji-abc"         │
│                                                              │
│  11. PUSH UNICO (dispara 1 solo build en Odoo.sh)            │
│      git push origin staging                                 │
│      ⚠ Este es el UNICO push de todo el epic                 │
└─────────────────────────────────────────────────────────────┘
                        │
                        ▼
              CRON ODOO (04:30 AM)
              ┌───────────────────────────┐
              │ Detecta GOJ-100 en Done    │
              │ Busca epic: start/done     │
              │ Calcula horas = delta      │
              │ Genera borrador timesheet  │
              └───────────────────────────┘
                        │
                        ▼
              MANAGER EN ODOO
              ┌───────────────────────────┐
              │ Revisa borrador            │
              │ Ajusta con "Total deseado" │
              │ Aprueba → registro horas   │
              └───────────────────────────┘
```

## Flujo de un Fix/Feat solitario (sin epic, sin workers)

```
  USUARIO
     │
     │ "Hay un bug en X" / "Necesito feature Y"
     ▼
┌──────────────────────────────────────────────┐
│  @lead                                        │
│                                               │
│  1. bd create "Fix: bug X" → itgoji-xyz       │
│  2. "¿Despacho worker? Creo la issue en       │
│      Linear y extraigo el identifier."        │
│     ⏸ ESPERA aprobación                       │
│  3. mcp: create issue → Linear retorna GOJ-300│
│     ⚠ Identifier asignado por Linear          │
│  4. bd label add itgoji-xyz linear:GOJ-300    │
│  5. @worker bd issue itgoji-xyz,              │
│     Linear: GOJ-300                           │
└──────────────┬────────────────────────────────┘
               ▼
┌──────────────────────────────┐
│  @worker                      │
│                               │
│  Implementa + verifica        │
│  git commit "fix: X [GOJ-300]"│
│  bd close itgoji-xyz          │
│  ⚠ NO push, NO toca Linear   │
└──────────────┬────────────────┘
               ▼
┌──────────────────────────────┐
│  @lead                        │
│                               │
│  mcp: update GOJ-300 → Done   │
│  bd sync && git commit "beads"│
│  git push origin staging      │
│  ⚠ UNICO push                │
└──────────────────────────────┘
               ▼
         CRON ODOO (04:30 AM)
         1 commit × 0.2h = 0.2h
```

## Regla: nunca reabrir Done

```
  GOJ-300 ya esta en Done
     │
     │ "Encontré otro bug relacionado"
     │
     │  ❌ NO reabrir GOJ-300
     │
     │  ✅ Crear GOJ-350:
     │     titulo: "fix: corregir validacion de GOJ-300"
     │     commits: "fix: validacion [GOJ-350]"
     │                                ▲
     │                                │
     │                    Identifier NUEVO, no el viejo
     ▼
  GOJ-300 queda en Done (registro limpio)
  GOJ-350 es un registro aparte (sus propias horas)
```

## Responsabilidades

```
┌────────────┬───────────────────────────────────────────┐
│   LEAD     │  Planifica, crea issues en beads + Linear, │
│            │  despacha workers, integra, cierra en      │
│            │  Linear, hace epic markers, push           │
├────────────┼───────────────────────────────────────────┤
│   WORKER   │  Lee spec, implementa, verifica, commitea  │
│            │  con [GOJ-YYY], cierra en beads.           │
│            │  NO toca Linear. NO hace push (parallel).  │
├────────────┼───────────────────────────────────────────┤
│   MANAGER  │  Revisa timesheets en Odoo, ajusta con     │
│            │  "Total deseado", aprueba.                 │
├────────────┼───────────────────────────────────────────┤
│   DEV      │  Comenta en chatter si no esta de acuerdo  │
│            │  con las horas. No puede editar horas.     │
└────────────┴───────────────────────────────────────────┘
```
