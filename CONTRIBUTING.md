# Normas de trabajo — ThreadLine

Normas del equipo para el proyecto intermodular (CRM para Ahora Soluciones).
Se aplican **igual a todos los miembros** desde el primer commit.

> ¿Nunca has usado Git o GitHub en equipo? Empieza por la [Guía rápida](docs/GUIA-RAPIDA.md).

---

## 1. Dónde está cada cosa

| Qué | Dónde |
|---|---|
| Historias de usuario (HU), actas, diagramas, documentación | [`ProyectoIntermodular-ThreadLine`](https://github.com/LJunLL/ProyectoIntermodular-ThreadLine) (este repo) |
| Código del backend (Spring Boot) | [`threadline-backend`](https://github.com/LJunLL/threadline-backend) |
| Código del frontend (Angular) | [`threadline-frontend`](https://github.com/LJunLL/threadline-frontend) |
| Tareas, responsables, estado y sprints | GitHub Projects → **ThreadLine** |
| Memoria oficial | Word (plantilla), subida a Teams en cada versión |
| Chat | WhatsApp, **solo para hablar**. Lo que se decida se apunta en un issue o en el acta |

> ⚠️ Los repos son **públicos**: nunca subir contraseñas, tokens ni datos reales.
> Usar variables de entorno o un `.env` (incluido en `.gitignore`).

---

## 2. Historias de usuario y tareas

### Cómo se crean
1. La **HU** se crea como issue en este repo: `HU-05 · Listado de clientes`, con el formato
   *"Como [rol], quiero [acción] para [beneficio]"* y criterios de aceptación *Dado / Cuando / Entonces*.
2. Cada **tarea técnica** se crea como issue en su repo (back o front), por ejemplo `GET /api/clientes`.
3. En la HU → ▾ junto a *Create sub-issue* → **Add existing issue** → se elige el repo y la tarea.
   La tarea queda enlazada como **sub-issue** y se añade sola al tablero.

### Campos del tablero
Cada tarea tiene:
- **Assignee**: un único responsable.
- **Sprint**: en qué sprint se hace.
- **Tipo**: `HU`, `Back`, `Front` o `Docs`.
- **Estimate**: puntos (en las HU).
- **Target date**: fecha de entrega. Es la que cuenta para plazos y fallos.

### Estados
`Todo` → `In progress` → `In review` → `Done`

| Estado | Quién lo cambia |
|---|---|
| `In progress` | El responsable, **a mano**, al empezar la tarea |
| `In review` | Automático, al abrir un PR con `Closes #N` |
| `Done` | Automático, al hacer merge del PR |

La HU se cierra cuando todas sus sub-issues están en `Done`.

---

## 3. Ramas

| Rama | Para qué | Se crea desde | Se fusiona en |
|---|---|---|---|
| `main` | Versión estable, al final de cada sprint. **Protegida** | — | — |
| `develop` | Integración de todo lo revisado. **Protegida** | `main` | `main` al cerrar el sprint |
| `feature/HU-XX-descripcion` | Una tarea nueva | `develop` | `develop` mediante PR |
| `fix/descripcion` | Corrección de un error | `develop` | `develop` mediante PR |
| `docs/descripcion` | Cambios de documentación | `develop` | `develop` mediante PR |

- **Nadie trabaja directamente en `main` ni en `develop`.** GitHub no lo permite.
- **Una rama = una tarea = un PR pequeño.** No se usan ramas personales.

---

## 4. Commits

Formato *Conventional Commits*: `tipo(ámbito): descripción en imperativo`

| Tipo | Uso | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad | `feat(clientes): añadir filtro por ciudad` |
| `fix` | Corrección de error | `fix(auth): corregir expiración del token` |
| `docs` | Documentación | `docs(actas): añadir acta del 11/12` |
| `test` | Pruebas | `test(clientes): cubrir cliente inexistente` |
| `refactor` | Mejora sin cambiar comportamiento | `refactor(api): extraer validación a servicio` |
| `chore` | Configuración, dependencias | `chore(deps): actualizar Spring Boot` |

Commits **pequeños y frecuentes**. Un único commit enorme al final de la tarea no es válido.

---

## 5. Pull requests

### Al abrir un PR
- **Base: `develop`** (nunca `main`, salvo en el cierre de sprint).
- En la descripción: qué se ha hecho y `Closes #N` con el número de la tarea.
- **Reviewers**: back → Kevin · front → Jun. Si el autor es el responsable de esa parte, revisa otro miembro.
- **Assignees**: el autor.

### Reglas (configuradas en GitHub)
- Hace falta **1 aprobación de otro miembro**. Nadie puede aprobar su propio PR.
- Si se suben cambios después de aprobar, la aprobación se anula y hay que revisar de nuevo.
- Todos los comentarios del revisor tienen que estar resueltos antes del merge.
- Solo se permite **Merge** (no *Squash* ni *Rebase*), para conservar el historial de cada autor.

### Quién hace el merge
El **autor**, cuando el PR está aprobado. Después borra la rama.

### Checklist del revisor
- [ ] Compila y funciona
- [ ] Cumple los criterios de aceptación de la HU
- [ ] Sigue las convenciones de ramas y commits
- [ ] No incluye credenciales ni archivos generados (`node_modules`, `target`…)
- [ ] El autor sabe explicarlo (ver §6)

---

## 6. Definition of Done y revisión

Una tarea está terminada cuando:
- [ ] Funciona y cumple los criterios de aceptación de la HU
- [ ] Su PR está revisado, aprobado y fusionado en `develop`
- [ ] **El autor sabe explicarla**

### Las 3 preguntas
1. **Qué hace:** cada clase y método del PR, con tus palabras.
2. **Por qué está así:** las decisiones principales (por qué en el service, por qué un DTO…).
3. **Un cambio pequeño en directo**, sin IA.

Se aprueba con **2 de 3 preguntas bien + el cambio hecho**.
No se pregunta por el funcionamiento interno del framework ni por código de otros.
**Las mismas preguntas para todos.**

---

## 7. Uso de IA

- Se puede usar como **ayuda**: dudas, explicaciones, revisar errores.
- **No** se pega código sin entenderlo ni se programa a base de prompts.
- Lo que cuenta es poder explicarlo. Decir "no lo sé" está bien una vez, si en la siguiente revisión ya se sabe.

---

## 8. Sprints y revisión semanal

### Sprints
- Duración: **2 semanas**.
- Al cerrar cada sprint: se prueba `develop` completo (front + back) y, si funciona,
  PR `develop` → `main` con título `Release Sprint N` y tag `v0.N`.

### Revisión semanal
- Cada uno explica lo que ha hecho a los demás (sirve también para preparar la presentación).
- Se revisan los PRs pendientes con las 3 preguntas.
- Se deja **acta** en `docs/actas/AAAA-MM-DD.md`:

```markdown
# Revisión semanal — 11/12/2026
Asistentes: ...

| Miembro | Tareas asignadas | Entregado | Explica su PR | Observaciones |
|---|---|---|---|---|
|  |  |  |  |  |

Decisiones:
- ...
```

---

## 9. Plazos, aplazamientos y fallos

**Aplazamiento** (no cuenta como fallo):
- Avisar en el grupo **al menos 2 días antes** de la *Target date*.
- **Uno por tarea**, y la nueva fecha **dentro del mismo sprint**.

**Cuenta como 1 fallo:**
- No entregar sin avisar.
- No entregar tras un aplazamiento.
- No saber explicar el PR tras una segunda oportunidad de 2-3 días.
- Una tarea que no se cierra en su sprint.
- Acumular 3 aplazamientos en total.

**Si hay fallos:**
1. **1.er fallo** → se habla con la persona y se apunta en el acta.
2. **2.º fallo** → la tarea se reasigna y queda registrado.
3. **3.er fallo** → se comunica al profesor con las actas.

Si a **mediados de enero** ya hay un patrón claro, se avisa al profesor sin esperar al tercer fallo.

---

*Estas normas las acordamos entre todos. Para cambiar algo, se propone en la revisión semanal y se actualiza este archivo mediante PR.*
