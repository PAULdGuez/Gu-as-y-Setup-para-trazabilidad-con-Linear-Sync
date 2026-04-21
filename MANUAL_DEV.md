# Linear Sync — Manual para Desarrolladores

> **Modulo:** `linear_sync` para Odoo 19
> **Stack:** Linear + GitHub + Odoo
> **Proposito:** Trazabilidad completa del desarrollo y generacion automatica de timesheets

---

## 1. Configuracion inicial de Git

Antes de empezar a trabajar, configura tu identidad de Git para que coincida con la que usas en Linear y Odoo:

```bash
git config user.name "Tu Nombre"
git config user.email "tu-email-de-linear@empresa.com"
```

> **Si omites este paso**, tus commits quedaran sin vincular a tu usuario en Odoo y no se generaran timesheets a tu nombre.

---

## 2. Jerarquia Linear a Odoo

Asi se mapean las entidades de Linear a modelos de Odoo:

| Entidad Linear | Modelo Odoo       | Detalle                                                    |
|----------------|-------------------|------------------------------------------------------------|
| **Initiative** | `project.project` | Proyecto raiz con `x_is_linear_initiative=True`            |
| **Project**    | `project.task`    | Task con `x_is_linear_project=True`, hijo de la iniciativa |
| **Issue**      | `project.task`    | Task normal, con `parent_id` apuntando al task del Project  |
| **Sub-issue**  | `project.task`    | Task con `parent_id` encadenado a la issue padre            |

La jerarquia se refleja en la navegacion de Odoo: al abrir una Iniciativa se ven sus Proyectos (como tasks), y dentro de cada Proyecto se ven las Issues.

---

## 3. Flujo de trabajo con Git

### Caso general (repos sin Odoo.sh)

En repos normales puedes crear branches libremente:

```bash
git checkout -b mi-feature
# trabajar, commitear
git push origin mi-feature
# crear PR, mergear
```

### Caso Odoo.sh (repos de modulos custom)

En Odoo.sh, **cada rama pusheada al remoto genera costos**. Por eso en repos de Odoo todos los devs trabajan directamente sobre `staging`. No crear branches remotas.

```bash
git checkout staging
git pull origin staging

# Trabajar y commitear
git add .
git commit -m "feat: descripcion [GOJ-XXX]"
git push origin staging
```

### Identifier de Linear en cada commit

El identifier lo asigna Linear automaticamente (ej: `GOJ-241`). **No inventar identifiers.** Siempre usar el que aparece en Linear.

**Un commit = un solo identifier.** No poner multiples identifiers en el mismo commit (ej: `fix: algo [GOJ-100] [GOJ-200]`).

El sistema usa la expresion regular `[A-Z]+-\d+` para extraer el identifier del mensaje del commit. Si no encuentra uno, el commit queda huerfano y no se vincula a ninguna task.

### Worktrees locales (opcional, para trabajo paralelo)

Si necesitas trabajar en dos cosas a la vez sin mezclar cambios, puedes usar git worktrees **localmente**. Odoo.sh no sabe que existen y no cobran.

```bash
# Crear worktree local
git worktree add ../mi-fix staging

# Trabajar en el worktree
cd ../mi-fix
git add .
git commit -m "fix: descripcion [GOJ-XXX]"

# Volver al repo principal y mergear
cd ../itgoji
git checkout staging
git merge mi-fix
git push origin staging

# Limpiar
git worktree remove ../mi-fix
```

---

## 4. Formato de commits

Incluye siempre el identifier de Linear en el mensaje del commit.

**Formatos validos:**

```
feat: implement payment gateway [GOJ-241]
GOJ-241: implement payment gateway
fix: correct date parsing [GOJ-118]
```

**Convenciones de prefijo:**

| Prefijo    | Uso                         |
|------------|-----------------------------|
| `feat`     | Nueva funcionalidad         |
| `fix`      | Correccion de bug           |
| `refactor` | Reestructuracion de codigo  |
| `test`     | Agregar o modificar tests   |
| `docs`     | Documentacion               |
| `chore`    | Mantenimiento, dependencias |

> **Commits anticipados (auto-relink):** si haces push con `[GOJ-XXX]` antes de que la task llegue a Odoo desde Linear, los commits se registran como "huerfanos". En cuanto la task llega por webhook, Odoo los vincula automaticamente y propaga el `project_id`. No hay que hacer nada manual.

---

## 5. Configurar agentes de IA

Si usas agentes de IA (Claude Code, OpenCode, etc.) para codear, hay 3 cosas que configurar:

### 1. Template del repositorio

Copiar el archivo `AGENT_TEMPLATE.md` a la raiz del repositorio como `CLAUDE.md` o `AGENT.md`. Este archivo contiene las reglas compactas que el agente lee al inicio de cada sesion: formato de commits, branches, estados de Linear, etc.

```bash
cp AGENT_TEMPLATE.md /ruta/al/repo/CLAUDE.md
```

### 2. Agentes @lead y @worker

Si usas OpenCode con agentes especializados, copiar los system prompts a la carpeta de agentes:

```bash
cp lead-agent.md ~/.config/opencode/agents/lead-agent.md
cp worker.md ~/.config/opencode/agents/worker.md
```

- **@lead** — planifica en beads, crea issues en Linear (extrae identifiers), despacha workers, integra y hace el unico push al final
- **@worker** — implementa una issue, commitea con `[GOJ-XXX]`, cierra en beads. No toca Linear ni hace push

### 3. Verificar que funciona

Reiniciar el editor y escribir `@` — deben aparecer los agentes. El diagrama completo del flujo esta en `DIAGRAMA_FLUJO_AGENTES.md`.

---

## 6. Sincronizacion beads y Linear (responsabilidad del Lead)

El sistema de tracking (beads) y Linear deben estar sincronizados. Cada issue de beads debe tener su espejo en Linear. El **lead** es responsable de crear y mantener esta sincronizacion.

### Epics

Cuando el lead planifica un epic en beads:

1. **Crear la issue padre en Linear** (en el proyecto correspondiente de la initiative)
   - Titulo: descripcion del epic
   - Owner: el dev responsable
   - Prioridad: segun urgencia
   - Status: "In Progress" cuando se empieza a trabajar

2. **Crear sub-issues en Linear** como hijas de la issue padre
   - Una sub-issue por cada task del epic
   - Owner: el dev que la implementara
   - Prioridad: segun orden de ejecucion
   - Rellenar todos los campos disponibles (descripcion, labels, etc.)

3. **El status de las sub-issues en Linear no necesita ser exacto** — lo importante es que el epic padre tenga el status correcto. Las sub-issues son informativas para el sistema de horas.

4. **El epic en beads y en Linear deben tener la misma estructura:**

```
beads:                          Linear:
itgoji-abc (epic padre)    ←→   GOJ-100 (issue padre)
  itgoji-abc.1 (task 1)    ←→   GOJ-101 (sub-issue)
  itgoji-abc.2 (task 2)    ←→   GOJ-102 (sub-issue)
  itgoji-abc.3 (task 3)    ←→   GOJ-103 (sub-issue)
```

### Fixes y commits sueltos (sin epic)

Cada fix o tarea individual tambien debe existir en Linear:

1. **Crear la issue en Linear** antes de empezar a codear
   - Titulo: descripcion del fix/tarea
   - Owner: el dev que lo hara
   - Prioridad, labels, descripcion: rellenar todo lo posible

2. **Usar el identifier de Linear** (`GOJ-XXX`) en los commits, no el de beads

3. **Mover a Done en Linear** cuando se complete (esto dispara el cron de timesheets)

### Por que ambos sistemas

| beads | Linear | Proposito |
|-------|--------|-----------|
| Planificacion interna | Visibilidad del equipo | beads planifica, Linear muestra |
| `beads: plan/claim/close` | Status de la issue | beads trackea el flujo del agente |
| `(itgoji-XXX)` en commits beads | `[GOJ-XXX]` en commits de codigo | beads identifica internamente, Linear vincula con Odoo |
| No genera timesheets | Genera timesheets | Las horas se calculan desde Linear+commits |

> **Regla:** todo lo que esta en beads debe estar en Linear. Linear es la fuente de verdad para timesheets y trazabilidad en Odoo.

---

## 7. Reglas de commits para tracking de horas

El sistema calcula las horas trabajadas de dos maneras, dependiendo del tipo de task.

### Issues sin epic markers (la mayoria de las tasks)

Las horas se calculan como: **numero de commits × horas default**.

Las horas default son configurables por el administrador (default: 0.2h por commit).

| Commits | Calculo | Horas |
|---------|---------|-------|
| 1 commit (fix rapido) | 1 × 0.2 | 0.2h |
| 3 commits | 3 × 0.2 | 0.6h |
| 10 commits | 10 × 0.2 | 2.0h |

No importa la separacion de tiempo entre commits — solo cuenta la cantidad.

Si necesitas mas o menos horas, deja un comentario en el chatter del resumen diario en Odoo mientras esta en estado **borrador**. El manager leera el comentario antes de aprobar.

### Epics (tareas con sub-issues, trabajo paralelo)

Para epics se usan marcadores de tiempo precisos en los commits:

1. **Asignar owner en Linear** (email del dev) en cada sub-issue ANTES de despachar workers.

2. Antes de despachar workers, hacer commit marcador de inicio en main:
   ```
   git commit --allow-empty -m "epic: start [GOJ-XXX]"
   git push
   ```

3. Los workers implementan cada sub-issue. Los commits deben incluir `[GOJ-YYY]` (identifier de la sub-issue, no el del epic padre).

4. Cuando todos los workers terminan, hacer commit marcador de fin en main:
   ```
   git commit --allow-empty -m "epic: done [GOJ-XXX]"
   git push
   ```

5. El sistema calcula: `timestamp "epic: done" - timestamp "epic: start" = horas trabajadas`.

> Las sub-issues son informativas — sus horas no suman al total del resumen. Solo cuenta el epic padre.

### Reglas importantes

- El commit `epic: start` se hace en main, antes de despachar workers
- El commit `epic: done` se hace en main, cuando todos los workers terminan
- Si un worker falla, esperar a que se resuelva antes de hacer `epic: done`
- El lead debe: crear issues en Linear, asignar owner, hacer epic markers, mover a Done

---

## 8. Configurar webhook de GitHub (una vez por repo)

Si trabajas en un repo nuevo que aun no tiene webhook configurado, pide al administrador que lo configure con estos parametros:

| Campo            | Valor                                              |
|------------------|----------------------------------------------------|
| Payload URL      | `https://TU-DOMINIO-ODOO/github/webhook`           |
| Content type     | `application/json`                                 |
| Secret           | El valor del parametro `linear_sync.github_webhook_secret` en Odoo |
| SSL verification | Enabled                                            |

En la seccion de eventos, seleccionar **"Let me select individual events"** y marcar unicamente: **Pushes** y **Pull requests**.

> Los webhooks llegan directamente a Odoo sin intermediarios. El secret es compartido entre GitHub y el parametro de sistema en Odoo; deben coincidir exactamente.

---

## 9. Flujo de trabajo diario

### Para cualquier repo

```
1. En Linear, toma una issue asignada a ti
               |
2. Nota el identifier (ej: GOJ-241)
               |
3. Trabaja y haz commits con [GOJ-XXX] en el mensaje
               |
4. Haz push al menos una vez al dia
               |
5. Al terminar, mueve la issue a "Done" en Linear
               |
               v
    El sistema automaticamente:
    - Actualiza la task en Odoo
    - Recopila todos tus commits
    - Calcula las horas trabajadas
    - Crea un borrador de timesheet
```

### Nota para repos Odoo.sh

En repos de Odoo, el paso 3 es sobre `staging` (sin crear branch). En repos normales puedes crear branch si lo necesitas.

---

## 10. Estados de Linear y su efecto

| Estado      | Significado                       | Efecto en el sistema                  |
|-------------|-----------------------------------|---------------------------------------|
| **Backlog** | La task existe, no se ha empezado | Sincronizada en Odoo, sin actividad   |
| **Todo**    | Planificada para este ciclo       | Sincronizada en Odoo, sin actividad   |
| **In Progress** | Estas trabajando en ella      | Activa, se registran commits          |
| **In Review**   | En revision de codigo (opcional) | Activa, se registran PRs           |
| **Done**        | Completada                    | Dispara la generacion de timesheet    |
| **Canceled**    | Cancelada                     | Sin efecto adicional                  |

> **Importante:** Marca "Done" cuando realmente terminaste. El cron diario (04:30 AM) genera el borrador de horas al dia siguiente para todas las tasks que pasaron a Done.

### Nunca reabrir tasks en Done

Si una task ya esta en Done y necesitas hacer ajustes o correcciones:

1. **No la reabras.** Crear una **issue nueva** en Linear (no una sub-issue de la original).
2. El titulo de la nueva issue debe ser explicito: `fix: corregir validacion de GOJ-241` o `fix: ajuste en calculo de descuento (continuacion de GOJ-241)`.
3. **No uses el identifier de la issue vieja** en los commits de la nueva. Usa el identifier de la issue nueva (ej: `GOJ-300`).

Esto garantiza que cada issue tiene su propio registro de horas y que el historial queda limpio: se hizo algo, se reviso, se encontro un ajuste, y ese ajuste es un nuevo registro.

---

## 11. Solicitar ajuste de horas

Si las horas calculadas de tu resumen diario no reflejan el trabajo real:

1. En Odoo, ve a **Proyecto → Linear Sync → Timesheets → Mis Resumenes**
2. Abre el resumen del dia en cuestion (debe estar en estado **Borrador**)
3. Deja un comentario en el **chatter** del resumen (no de la task) indicando las horas reales y una breve justificacion
4. El manager leera el comentario y ajustara con el campo "Total deseado" antes de aprobar

> No puedes editar las horas directamente. Solo el manager puede ajustarlas.

---

## 12. Consultar tus datos en Odoo

Todo se sincroniza automaticamente. Para revisar tus borradores de horas, navega en Odoo:

**Proyecto → Linear Sync → Timesheets → Mis Resumenes**

> 📸 Captura sugerida: vista Mis Resumenes mostrando un borrador con horas calculadas

Ahi veras los drafts generados para tus tasks completadas, con las horas calculadas por el sistema.

> Los borradores se generan automaticamente cada dia a las **04:30 AM** (cron de Odoo) para las tasks que movieron a Done el dia anterior. Si no ves tu draft a esa hora, contacta al manager para que use el wizard de regeneracion.

---

## 13. Navegacion en Odoo (lo que ve el dev)

```
Proyecto
  Linear Sync
    Vistas Linear
      Iniciativas          ← las initiatives de Linear
      Proyectos            ← los projects de Linear
      Tareas               ← las issues de Linear
    Commits                ← tus commits registrados
    Timesheets
      Mis Resumenes        ← tus borradores de horas
    Dashboard de Actividad ← graficas de commits por dev
    Attachments            ← archivos de Linear
```

> 📸 Captura sugerida: menu desplegado de Linear Sync mostrando el dropdown completo

> Las secciones de "Resumenes Diarios", "Generar resumenes de un dia", "Configuracion" y "Mapeo de Usuarios" solo son visibles para el manager/admin.

---

## 14. Resumen rapido

| Que hacer                   | Como                                                          |
|-----------------------------|---------------------------------------------------------------|
| Configurar git              | `git config user.email "tu-email-de-linear"`                  |
| Hacer commit                | `git commit -m "feat: descripcion [GOJ-XXX]"` (1 identifier por commit) |
| Push                        | Al menos una vez al dia                                       |
| En repos Odoo.sh            | Trabajar directo en `staging`, sin branches remotas     |
| Terminar task               | Mover a "Done" en Linear                                      |
| Task necesita ajuste        | Crear issue NUEVA, no reabrir la vieja                        |
| Solicitar ajuste de horas   | Comentar en el chatter del resumen diario en Odoo (estado Draft) |
| Ver timesheets              | Odoo → Proyecto → Linear Sync → Timesheets → Mis Resumenes    |
