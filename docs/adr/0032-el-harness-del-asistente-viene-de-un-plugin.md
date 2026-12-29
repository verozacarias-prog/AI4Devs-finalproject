# 0032 — Los hooks, los comandos y el agente revisor vienen del plugin fastapi-harness

- Estado: Aceptada
- Fecha: 2026-11-22

## Contexto

Los hooks del [ADR 0031](0031-hooks-del-asistente.md), los cuatro comandos y el agente revisor
del [ADR 0022](0022-revision-de-pull-requests-con-un-agente-del-repositorio.md) vivían en
`.claude/`, dentro de Platita. Cambiar uno pedía una rama de Platita con sus verificadores, el
revisor y el portal: mejorar el proceso frenaba al producto. Y lo aprendido no se podía usar en
otro proyecto Python y FastAPI.

## Decisión

1. **Vienen de un plugin de Claude Code,** `fastapi-harness`, del repositorio público
   `verozacarias-prog/fastapi-harness`. Platita lo toma de un marketplace propio,
   `platita-harness`, que es un archivo de este repositorio:
   `.claude/fastapi-harness/.claude-plugin/marketplace.json`. Ese archivo fija el tag, y
   `.claude/settings.json` lo declara. Cada clon lo instala una vez, desde la raíz:

   ```sh
   claude plugin marketplace add ./.claude/fastapi-harness
   claude plugin install fastapi-harness@platita-harness --scope project
   ```

   El marketplace es propio porque Claude Code los registra por usuario y por nombre, con una
   sola versión: si dos proyectos de una misma máquina comparten el del plugin, actualizar uno
   desinstala el otro. Con un nombre por proyecto, cada uno toma, cambia o quita su versión sin
   tocar a los demás. El archivo está en la carpeta que el plugin reserva para las notas del
   proyecto a propósito: ahí, cambiarlo pregunta ([ADR 0031](0031-hooks-del-asistente.md)).
2. **Qué controlan los hooks lo sigue decidiendo el ADR 0031;** este decide de dónde vienen.
   Lo que es solo de Platita está en `.claude/fastapi-harness.json`:
   - `frontend/e2e/compose.env` como archivo que se puede leer;
   - las carpetas de tests, `backend/tests/` y `frontend/e2e/`, y los `*.test.ts(x)` del
     dashboard;
   - la línea «Aprobado por» de `docs/features/*/spec.md`;
   - las migraciones de `backend/migrations/versions/`;
   - las dos suites del cierre del turno, la del backend y la del dashboard;
   - el despliegue con Render, que se rechaza, y el set de regresión con `--run`, que pregunta;
   - la sección de `AGENTS.md` que cada mensaje cita.
3. **La salida para explorar en local** pasa a llamarse `HARNESS_ALLOW_RED`, porque el plugin
   no conoce a Platita. Reemplaza a `PLATITA_PERMITIR_ROJO`.
4. **Los comandos y el agente traen el método;** lo propio de Platita está en `AGENTS.md`, que
   leen completo, y en los documentos de `docs/` que `AGENTS.md` les indica. Platita no usa las notas que el plugin permite por comando: lo
   que estaba ahí ya estaba escrito en la especificación, o pasó a ella. Se invocan con el
   prefijo del plugin, como `/fastapi-harness:spec-drift` y el agente
   `fastapi-harness:pr-reviewer`.
5. **Los tests de los hooks** corren en el pipeline del plugin, donde cambian. El de Platita ya
   no los corre.
6. **Una versión nueva** se toma en un pull request que cambia `ref` en el archivo del
   marketplace propio. Después, cada clon la instala:

   ```sh
   claude plugin marketplace update platita-harness
   claude plugin update fastapi-harness@platita-harness --scope project
   ```

7. **Este ADR es el único lugar de la especificación que nombra el plugin,** junto con el
   [apartado del plugin](../flujo-de-trabajo-con-ia.md#plugin) del flujo de trabajo con IA y
   los comandos de instalación de [cómo colaborar](../como-colaborar.md). El resto habla de cada
   pieza por su rol: `/ticket`, `/spec-drift`, `/security-audit`, `/ui-states` y `pr-reviewer`
   son los nombres de Platita, y ese apartado dice cómo se invoca cada una. Cambiar de harness
   es cambiar `.claude/settings.json`, el marketplace propio, su configuración, ese apartado y
   esos comandos, y escribir un ADR nuevo que reemplace a este.

## Consecuencias

### Positivas

- El harness se cambia y se versiona sin abrir una rama de Platita.
- Sirve para otros proyectos Python y FastAPI, con su propia configuración.
- Platita toma una versión nueva cuando decide, y un hook roto no le llega hasta que cambia el
  tag.
- Otro proyecto de la misma máquina puede usar otra versión del plugin, y ninguno afecta al otro.

### Negativas y costos asumidos

- Un clon sin el `plugin install` trabaja sin hooks, y solo `/plugin` lo muestra.
- El pipeline de Platita ya no prueba los hooks: confía en la versión que fija.
- Para saber qué hace un hook hay que leer dos lugares: el plugin y la configuración de Platita.
- Los hooks instalados viven fuera del repositorio, en la caché de plugins de Claude Code. El
  control de que cambiar los hooks pregunta no llega ahí: solo los protege el permiso de Claude
  Code para escribir fuera del directorio de trabajo.
- Dos copias de Platita en una misma máquina, como un worktree, comparten el nombre
  `platita-harness` y por lo tanto la versión: la independencia es entre proyectos distintos.

## Alternativas descartadas

- **Enlaces simbólicos en `~/.claude`, desde un repositorio aparte:** sirve en una sola
  máquina; otro clon y el pipeline no lo ven.
- **Una copia dentro de Platita que un script actualiza:** cada versión nueva sería igual un
  pull request de Platita con todo el código del harness.
- **Dejarlo como estaba:** es lo que frenaba al producto.
- **El marketplace del propio plugin:** ata a todos los proyectos de una máquina a la misma
  versión. Fue la primera forma de este ADR, hasta el 29/12/2026.

---

Mientras no lleve la marca `En producción desde`, este ADR se corrige en este archivo. Con la
marca es inmutable: si la decisión queda sin efecto, no edites este archivo; creá uno nuevo y
cambiá el Estado de este a "Reemplazada por NNNN".
