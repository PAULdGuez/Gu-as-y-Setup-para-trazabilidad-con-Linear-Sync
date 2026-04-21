# Linear Sync — Manual para Manager / Admin

> **Modulo:** `linear_sync` para Odoo 19
> **Proposito:** Trazabilidad completa del desarrollo y generacion automatica de timesheets

---

## 1. Navegacion en Odoo

### Menu Proyecto

Linear Sync vive como sub-menu dentro del modulo **Proyecto**:

```
Proyecto
  Iniciativas
  Proyectos (nativo Odoo)
  Tareas (nativo Odoo)
  Linear Sync
    Vistas Linear
      Iniciativas
      Proyectos
      Tareas
    Commits
    Timesheets
      Resumenes Diarios
      Mis Resumenes
      Generar resumenes de un dia
    Dashboard de Actividad
    Attachments
    Configuracion
      Mapeo de Usuarios
  Reportes
  Configuracion
```

### Jerarquia Linear a Odoo

| Entidad Linear | Modelo Odoo       | Detalle                                             |
|----------------|-------------------|-----------------------------------------------------|
| Initiative     | `project.project` | Proyecto con `x_is_linear_initiative=True`          |
| Project        | `project.task`    | Task con `x_is_linear_project=True`                 |
| Issue          | `project.task`    | Task con `parent_id` apuntando al task del Project  |
| Sub-issue      | `project.task`    | Task con `parent_id` encadenado a la issue padre    |

### Vistas principales

| Vista                                | Descripcion                                                        | Acceso   |
|--------------------------------------|--------------------------------------------------------------------|----------|
| Vistas Linear > Iniciativas          | Proyectos Odoo marcados como iniciativas de Linear                 | Manager+ |
| Vistas Linear > Proyectos            | Tasks marcadas como proyectos de Linear, agrupadas por estado      | Todos    |
| Vistas Linear > Tareas               | Tasks sincronizadas desde Linear (issues)                          | Todos    |
| Commits                              | Todos los commits registrados, agrupables por repo/branch/usuario  | Todos    |
| Timesheets > Resumenes Diarios       | Vista global de todos los borradores de horas                      | Manager+ |
| Timesheets > Mis Resumenes           | Solo los del usuario actual                                        | Todos    |
| Timesheets > Generar resumenes...    | Wizard manual para regenerar summaries de una fecha                | Manager+ |
| Dashboard de Actividad               | Graficas de commits por dev/dia/semana/mes/proyecto                | Todos    |
| Attachments                          | Archivos vinculados desde Linear                                   | Todos    |
| Configuracion > Mapeo de Usuarios    | Vincular usuarios entre Odoo, GitHub y Linear                      | Admin    |

---

## 2. Dashboard de Actividad

Vista unica con:

- Grafica de barras con commits por desarrollador (por defecto).
- Cambio entre barras, lineas y pie.
- Agrupacion por Dev, Dia, Semana, Mes o Proyecto.
- Vistas adicionales de pivot y lista para analisis detallado.

**Ruta:** Proyecto > Linear Sync > Dashboard de Actividad

> 📸 Captura sugerida: Dashboard con grafica de barras mostrando commits por dev

---

## 3. Revisar y aprobar timesheets

### Paso a paso

1. Ir a **Proyecto > Linear Sync > Timesheets > Resumenes Diarios**.

> 📸 Captura sugerida: lista de resumenes diarios con columnas Usuario, Fecha, Horas, Estado

2. Abrir un borrador. Campos disponibles:

| Campo             | Descripcion                                                        |
|-------------------|--------------------------------------------------------------------|
| Usuario           | Quien trabajo                                                      |
| Fecha             | Cuando se completo la task                                         |
| Task              | La task vinculada                                                  |
| Proyecto          | Nombre del Linear Project                                          |
| Horas estimadas   | Lo que el sistema calculo (readonly)                               |
| Total deseado     | Total de horas que el manager quiere asignar (editable solo por manager) |
| Ajuste            | Diferencia calculada automaticamente (readonly)                    |

### Flujo de aprobacion

```
Borrador creado por el cron (04:30 AM)
          |
          v
El desarrollador puede:
- Ver sus horas calculadas (readonly)
- Dejar comentarios en el chatter si no esta de acuerdo
          |
          v
El manager revisa y decide:
- Ajustar con "Total deseado" si es necesario
- "Aprobar"  -> Se crea un registro real de horas (account.analytic.line)
- "Rechazar" -> Se solicita motivo del rechazo
```

> Los desarrolladores no pueden editar las horas. Solo pueden dejar comentarios en el chatter del borrador para solicitar ajustes.

### Donde se registran las horas aprobadas

Al aprobar un borrador, se crea automaticamente un registro en **Registro de horas** (`account.analytic.line`), vinculado al proyecto, la task y el usuario correspondiente.

### Total deseado y ajuste de horas

El manager puede fijar un total diferente al calculado escribiendo en el campo **"Total deseado"**. El campo **"Ajuste"** se calcula automaticamente como la diferencia entre el total deseado y las horas calculadas. El campo "Ajuste" es readonly y no se puede editar directamente.

**Ejemplo:**

```
Horas Calculadas:   7.00    (readonly)
Total deseado:      4.00    <- el manager escribe aqui
Ajuste:            -3.00    (readonly, calculado: 4.00 - 7.00)
```

> 📸 Captura sugerida: form de un borrador mostrando Horas Calculadas, Total deseado y Ajuste

| Caracteristica    | Detalle                                                              |
|-------------------|----------------------------------------------------------------------|
| Total deseado     | Editable solo por manager. Dejar en 0 para no ajustar.               |
| Ajuste            | Readonly. Se calcula: `total_deseado - horas_calculadas`             |
| Readonly cuando   | Ambos campos se bloquean en estado `approved` o `rejected`           |
| Restriccion       | Total deseado no puede ser negativo                                  |

**Casos de uso:**
- El sistema calculo 7h pero el manager sabe que fueron 4h: escribir 4 en "Total deseado".
- El sistema calculo 6h pero hubo una reunion extra de 2h: escribir 8 en "Total deseado".
- Sin ajuste necesario: dejar "Total deseado" en 0.

**Al aprobar con ajuste distinto de 0:**

Se crea una linea adicional en Registro de horas con:

- **Nombre:** `Ajuste manual <usuario> <fecha>`
- **Proyecto:** el configurado como "Project holder para ajustes manuales" en Ajustes > Configuracion > Linear Sync
- **Horas:** el valor del ajuste (positivo o negativo)
- **Usuario/Fecha:** los del borrador

> Si el project holder no esta configurado y se intenta aprobar con ajuste distinto de 0, Odoo muestra un error pidiendo configurarlo primero.

---

## 4. Generar resumenes de un dia

**Ruta:** Proyecto > Linear Sync > Timesheets > Generar resumenes de un dia

Wizard reservado a manager para regenerar los borradores de una fecha especifica. Util cuando el cron fallo, llegaron commits tardios o un dev reporta su summary incompleto.

| Campo                        | Descripcion                                                                               |
|------------------------------|-------------------------------------------------------------------------------------------|
| Fecha                        | Dia a regenerar. No puede ser futuro ni mas de 30 dias atras.                            |
| Usuarios                     | Opcional. Si se deja vacio, procesa a todos los usuarios con tasks Done ese dia.          |
| Forzar incluso aprobados     | Si esta activo, tambien regenera summaries ya aprobados y elimina sus `account.analytic.line`. Por defecto desactivado. |

> **Advertencia:** "Forzar incluso aprobados" elimina registros de horas aprobados de forma irreversible. Aparece una doble confirmacion antes de ejecutar.

---

## 5. Ver timesheet desde una task

Al abrir cualquier task con un borrador asociado, aparece un boton **"Timesheet"** (icono de reloj) en la barra superior. Click en ese boton para ir directamente al borrador.

---

## 6. Mapeo de usuarios

**Ruta:** Proyecto > Linear Sync > Configuracion > Mapeo de Usuarios

Crear un registro por cada desarrollador:

| Campo           | Descripcion                               | Ejemplo                               |
|-----------------|-------------------------------------------|---------------------------------------|
| Usuario Odoo    | Seleccionar el usuario de Odoo            | Paul Hernandez                        |
| Email GitHub    | El email que usa en Git                   | paulhernandez@ejemplo.com             |
| Username GitHub | Su nombre de usuario en GitHub            | PAULdGuez                             |
| Email Linear    | Su email en Linear                        | paulhernandez@ejemplo.com             |

> Si un dev no tiene mapeo, sus commits quedan sin vincular y en las tasks aparece un campo "Asignado sin registro" con su email de Linear.

---

## 7. Persona sin registro

Cuando en Linear se asigna una issue a alguien sin usuario mapeado en Odoo:

- En la task aparece un campo amarillo **"Asignado sin registro"** con el email o nombre de Linear.
- Para resolverlo: crear el mapeo en Proyecto > Linear Sync > Configuracion > Mapeo de Usuarios.
- El campo desaparece y se vincula al usuario correcto automaticamente en el proximo webhook.

---

## 8. Vistas de proyecto

Al abrir un proyecto (Iniciativa) se ve:

| Elemento        | Descripcion                                                                       |
|-----------------|-----------------------------------------------------------------------------------|
| Lead en Linear  | Si no hay gerente asignado en Odoo, muestra el email del lead de Linear           |
| Team Linear     | El equipo de Linear al que pertenece                                              |
| Tab Linear      | URL en Linear, estado, prioridad, labels, commits, PRs                            |
| Boton Tasks     | Conteo de tasks (Proyectos Linear) del proyecto                                   |
| Boton Timesheet | En cada task, redirige al borrador de Timesheets si existe                        |

La barra de etapas superior usa etapas nativas de Odoo, cuyo mapeo con estados de Linear se configura en Ajustes > Configuracion > Linear Sync.

El chatter de cada task muestra los comentarios hechos en Linear, permitiendo al manager ver la discusion sin entrar a Linear.

---

## 9. Lo que NO se puede hacer desde Odoo

| Accion                               | Resultado                                   |
|--------------------------------------|---------------------------------------------|
| Cambiar el estado de una task        | No afecta Linear                            |
| Crear tasks en Odoo                  | No las crea en Linear                       |
| Modificar datos sincronizados        | Solo para visualizacion y gestion interna   |

> La sincronizacion es **unidireccional: Linear hacia Odoo**. Los cambios deben hacerse siempre en Linear.

---

## 10. Configuracion de Linear Sync

**Ruta:** Ajustes > Configuracion > Linear Sync

> 📸 Captura sugerida: pantalla de Ajustes > Linear Sync mostrando los bloques de mapeo, deep sync toggle y horas default

Requiere pertenecer al grupo `linear_sync.group_linear_admin`.

### Mapeo de estados Linear a etapas Odoo

**Initiative status a project.project stage:**

| Estado Initiative | Etapa Odoo sugerida |
|-------------------|---------------------|
| Planned           | Por hacer           |
| Active            | En progreso         |
| Completed         | Hecha               |

**Project status a project.task type:**

| Estado Project | Etapa Odoo sugerida |
|----------------|---------------------|
| Backlog        | Por hacer           |
| Planned        | Por hacer           |
| Started        | En progreso         |
| Paused         | Pausado             |
| Completed      | Hecha               |
| Canceled       | Cancelada           |

Cuando llega un evento via webhook, Odoo coloca el registro en la etapa correspondiente segun este mapeo. Si el manager mueve el registro manualmente, el webhook no sobrescribe ese ajuste a menos que el estado en Linear realmente cambie.

> Si un mapeo queda vacio, el webhook no toca la etapa del registro cuando llega con ese estado.

### Boton "Re-aplicar mapeo"

Recorre todos los projects sincronizados de Linear y actualiza su etapa en Odoo segun el mapeo vigente. Util al configurar el mapeo por primera vez o al cambiar las asignaciones.

> Atencion: sobrescribe los ajustes manuales de etapa previos del manager.

### Sincronizacion profunda (Deep Sync)

Cuando este toggle esta activado, al recibir un webhook de actualizacion de cualquier proyecto de Linear, el sistema importa la jerarquia completa de iniciativas asociadas (proyectos, issues, sub-issues). Util para asegurarse de que Odoo refleje el estado completo de Linear sin gaps.

### Bloque "Resumen diario Timesheets"

| Parametro                          | Descripcion                                                                                        |
|------------------------------------|----------------------------------------------------------------------------------------------------|
| Horas default por commit           | Horas asignadas por cada commit en issues sin marcadores epic. Calculo: commits × default (configurable, default: 0.2h) |
| Project holder para ajustes manuales | Proyecto Odoo donde se imputan las lineas de ajuste del campo "Ajuste" del borrador             |

### Guardar

Al hacer click en **Guardar**, los valores se persisten en `ir.config_parameter`. No requiere reinicio ni upgrade.

---

## 11. Configuracion de webhooks (Admin)

Los webhooks van directamente a Odoo, sin intermediarios.

### Linear (una vez, nivel workspace)

1. Ir a **Linear > Settings > API > Webhooks > New webhook**.
2. Configurar:

| Campo          | Valor                                                         |
|----------------|---------------------------------------------------------------|
| URL            | `https://TU-DOMINIO-ODOO/linear/webhook`                     |
| Signing secret | El que Linear genera automaticamente                         |
| Eventos        | Todos (Issues, Comments, Projects, Initiatives, etc.)         |

3. Copiar el Signing secret generado por Linear y guardarlo en Odoo:
   - **Ruta:** Ajustes > Tecnico > Parametros del Sistema
   - **Clave:** `linear_sync.linear_signing_secret`

### GitHub (por cada repositorio del equipo)

1. Ir a **GitHub > Repo > Settings > Webhooks > Add webhook**.
2. Configurar:

| Campo        | Valor                                              |
|--------------|----------------------------------------------------|
| Payload URL  | `https://TU-DOMINIO-ODOO/github/webhook`           |
| Content type | `application/json`                                 |
| Secret       | El valor definido en `linear_sync.github_webhook_secret` |
| Eventos      | Pushes + Pull requests                             |

### Parametros del sistema en Odoo

**Ruta:** Ajustes > Tecnico > Parametros del Sistema

| Clave                                  | Descripcion                                           |
|----------------------------------------|-------------------------------------------------------|
| `linear_sync.linear_signing_secret`    | Signing secret del webhook de Linear                  |
| `linear_sync.github_webhook_secret`    | Secret compartido con GitHub                          |
| `linear_sync.linear_api_token`         | API key de Linear para consultas directas             |

---

## 12. Cron de generacion de resumenes

El cron **"Linear Sync: Generar resumenes diarios"** se ejecuta a las **04:30 AM** diariamente. Procesa las tasks que pasaron a Done el dia anterior y genera borradores de timesheet con calculo de horas:

- **Con epic markers** (`epic: start/done`): usa delta de timestamps (medicion precisa)
- **Sin epic markers**: usa `numero de commits × horas default` (configurable, default 0.2h por commit)

Caracteristicas:

- **Aislamiento por usuario:** si falla la generacion para un usuario, los demas no se ven afectados.
- **Hora configurable:** Ajustes > Tecnico > Acciones planificadas. Buscar "Linear Sync: Generar resumenes diarios" y editar "Proxima ejecucion".

---

## 13. Onboarding de un nuevo dev

```
[ ] Crear usuario en Odoo (si no existe)
[ ] Crear empleado vinculado al usuario (necesario para timesheets)
[ ] Crear mapeo de usuario (Proyecto > Linear Sync > Configuracion > Mapeo)
[ ] Pedirle que configure su git email: git config user.email "email-de-linear"
[ ] Verificar que el webhook de GitHub esta configurado en sus repos
[ ] Explicarle el formato de branches y commits (ver MANUAL_DEV.md)
[ ] Asignarle el rol en Odoo:
    Ajustes > Usuarios > seleccionar usuario > seccion "Otro" >
    campo "Linear Sync" > elegir: Desarrollador / Manager / Administrador
    (Desarrollador: ve solo sus datos. Manager: ve todo. Admin: configura todo.)
```
