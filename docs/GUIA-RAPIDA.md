# Guía rápida — Cómo trabajamos en ThreadLine

Guía para quien no ha usado Git ni GitHub en equipo. Las normas completas están en `CONTRIBUTING.md`.

---

## 1. Conceptos básicos

| Palabra | Qué es |
|---|---|
| **Repositorio (repo)** | Una carpeta del proyecto guardada en GitHub. Tenemos 3: documentación, backend y frontend. |
| **Issue** | Una tarea apuntada en GitHub. Tiene número (`#5`), responsable y estado. |
| **HU (historia de usuario)** | Una funcionalidad vista desde el usuario: "Como comercial, quiero ver mis clientes…". Se divide en tareas de back y front. |
| **Tablero (Project)** | Donde vemos todas las tareas y en qué estado están. |
| **Rama (branch)** | Una copia del código donde trabajas sin afectar a los demás. |
| **Commit** | Guardar un punto de tu trabajo con un mensaje que explica qué has hecho. |
| **Push** | Subir tus commits a GitHub. |
| **Pull request (PR)** | Pedir que tu rama se una al código común. Otro compañero la revisa antes. |
| **Merge** | Unir tu rama al código común, cuando el PR está aprobado. |

---

## 2. Preparación (solo la primera vez)

1. **Crea una cuenta en GitHub** y pasa tu usuario a Jun.
2. **Acepta las invitaciones** que te lleguen por correo o en la campanita de GitHub (los repos y el tablero).
3. **Instala Git** en tu ordenador: <https://git-scm.com>
4. **Configura tu nombre y correo** (salen en tus commits):
   ```bash
   git config --global user.name "Tu Nombre"
   git config --global user.email "tu-correo@ejemplo.com"
   ```
5. **Descarga el repo** en el que vayas a trabajar (botón verde *Code* en GitHub → copia la URL):
   ```bash
   git clone https://github.com/LJunLL/threadline-backend.git
   ```

---

## 3. Dónde ver tus tareas

Entra en el tablero **ThreadLine** (en GitHub: perfil de Jun → *Projects*).

- **My items** → solo tus tareas.
- **Board** → todas las tareas por columnas.

| Columna | Significa |
|---|---|
| **Todo** | Pendiente de empezar |
| **In progress** | Alguien la está haciendo |
| **In review** | Hay un PR esperando revisión |
| **Done** | Terminada (se mueve sola al hacer merge) |

Cuando empieces una tarea, cámbiala tú a **In progress**.

---

## 4. Cómo hacer una tarea, paso a paso

Ejemplo: tienes la tarea **#3 · GET /api/clientes** en el backend.

### Paso 1 — Ponte al día
```bash
git checkout develop
git pull
```
> Te colocas en la rama común (`develop`) y descargas lo último que han subido los demás.

### Paso 2 — Crea tu rama para la tarea
```bash
git checkout -b feature/HU-05-listado-clientes
```
> Una rama nueva **por cada tarea**. Nunca trabajes directamente en `develop` ni en `main`.

### Paso 3 — Trabaja y guarda con commits
Cada vez que termines un trozo que funcione:
```bash
git add .
git commit -m "feat(clientes): añadir endpoint GET /api/clientes"
```
> Mejor muchos commits pequeños que uno enorme al final.

### Paso 4 — Antes de terminar, trae lo último de develop
```bash
git checkout develop
git pull
git checkout feature/HU-05-listado-clientes
git merge develop
```
> Así, si hay conflictos con el código de otros, los resuelves tú antes de pedir revisión.

### Paso 5 — Sube tu rama
```bash
git push -u origin feature/HU-05-listado-clientes
```

### Paso 6 — Abre el pull request
1. Entra en el repo en GitHub → botón amarillo **Compare & pull request**
   (o pestaña *Pull requests* → *New pull request*).
2. Comprueba arriba: **base: `develop`** ← **compare: tu rama**.
3. Título claro y en la descripción escribe `Closes #3` (el número de tu tarea).
4. Derecha → **Reviewers**: elige al compañero que revisa (back → Kevin, front → Jun).
5. **Create pull request**. La tarea pasa sola a *In review*.

### Paso 7 — Revisión
- El revisor lee tu código y puede dejarte comentarios.
- Si te pide cambios: los haces **en la misma rama**, `commit` y `push`. El PR se actualiza solo.
- En la revisión te hará **3 preguntas** sobre tu código (qué hace, por qué está así y un cambio pequeño en directo).

### Paso 8 — Merge
Cuando el revisor apruebe → pulsa **Merge pull request** → **Delete branch**.
La tarea pasa sola a **Done**. ✅

Y para la siguiente tarea, vuelves al **Paso 1**.

---

## 5. Si te toca revisar

1. Te llega un aviso: *"X requested your review"*.
2. Abre el PR → pestaña **Files changed** → lee los cambios.
3. Para comentar una línea: pasa el ratón por encima → **+** → escribe.
4. Al terminar: **Review changes** →
   - **Approve** si está bien.
   - **Request changes** si hay que corregir algo.

---

## 6. Problemas típicos

| Problema | Qué hacer |
|---|---|
| "No me deja hacer push a `develop`" | Es normal: está protegida. Trabaja en tu rama y abre un PR. |
| No sale el botón amarillo del PR | Pestaña *Pull requests* → *New pull request* → elige tu rama. |
| El PR apunta a `main` | Cambia **base** a `develop` antes de crearlo. |
| Aparece un **conflicto** | Git te marca las líneas en conflicto. Elige qué código se queda, guarda, `git add .` y `git commit`. Si no lo ves claro, pregunta en el grupo. |
| He subido una contraseña sin querer | Avisa **enseguida** en el grupo. Los repos son públicos. |
| No sé hacer algo | Pregunta en el grupo, no por privado. Así la respuesta le sirve a todos. |

---

## 7. Resumen en una línea

**develop actualizado → rama nueva → commits → push → pull request → revisión → merge**
