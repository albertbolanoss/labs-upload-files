---
name: feature-spec
description: Genera la especificación de la siguiente fase sin iniciar en specs/roadmap.md. Lee la constitución (mission, tech-stack, roadmap), hace tres preguntas agrupadas, escribe specs/YYYY-MM-DD-<feature>/requirements.md, plan.md y validation.md en una rama nueva, y luego hace commit, push y abre un PR en borrador condicionado a la CI de GitHub Actions. Úsalo solo cuando el usuario lo invoque directamente.
disable-model-invocation: true
---

# Feature Spec

Convierte la siguiente fase sin iniciar del roadmap en una especificación revisable, en su propia rama y en un PR en borrador:

| Archivo | Propósito |
|------|---------|
| `specs/YYYY-MM-DD-<feature>/requirements.md` | Qué entrega la fase y por qué: historias de usuario, criterios de aceptación, qué está dentro y fuera del alcance |
| `specs/YYYY-MM-DD-<feature>/plan.md` | Cómo se construye: tareas ordenadas, cada tarea de funcionalidad emparejada con una tarea de prueba |
| `specs/YYYY-MM-DD-<feature>/validation.md` | Cómo demostramos que está terminada: matriz de pruebas, checks de CI, checks manuales, criterios de salida |

## Reglas base

- **La constitución es la fuente de verdad.** `specs/mission.md`, `specs/tech-stack.md` y `specs/roadmap.md`, más las respuestas del usuario en esta sesión. Nunca inventes requisitos, tecnologías ni criterios de aceptación. Si algo no está decidido, escribe `TBD` con una nota de una línea.
- **Pregunta antes de escribir.** Haz exactamente una llamada a AskUserQuestion con exactamente tres preguntas (alcance, decisiones clave, validación) antes de crear cualquier archivo o rama.
- **Toda tarea de funcionalidad tiene una tarea de prueba.** Sin excepciones en `plan.md`.
- **Nunca hagas commit en `main`.** Todo el trabajo va en una rama nueva y en un PR en **borrador**.
- **Limítate a una sola fase.** No especifiques, implementes ni marques como hecho trabajo de otras fases. No escribas código de aplicación.

## Paso 1: Leer la constitución

1. Lee completos `specs/mission.md`, `specs/tech-stack.md` y `specs/roadmap.md`. Si falta alguno, detente y dile al usuario que ejecute primero `/create-constitution`.
2. De `tech-stack.md`, anota: stack, herramientas de pruebas, pipeline de CI y sus disparadores, nomenclatura de ramas, rama base (por defecto `main`), reglas de PR.

## Paso 2: Encontrar la siguiente fase sin iniciar

Recorre las fases de `roadmap.md` en orden. Una fase está **sin iniciar** cuando se cumplen todas estas condiciones:

- Ninguno de sus entregables está marcado (`- [x]`).
- No existe una carpeta `specs/*-<feature>/` para ella (ejecuta `ls specs/`).
- No existe ninguna rama local ni remota para ella (`git branch -a`).

Elige la primera fase sin iniciar. Si todas las fases están iniciadas o terminadas, detente y dilo. Si una fase anterior está iniciada pero sin terminar, dile al usuario cuál es y luego continúa con la siguiente fase sin iniciar.

Deriva `<feature>` como un slug corto en kebab-case del título de la fase (por ejemplo `Phase 2: Record feedstock intake` → `record-feedstock-intake`). Usa la fecha de hoy para `YYYY-MM-DD`.

## Paso 3: Hacer tres preguntas agrupadas

Primero redacta la especificación mentalmente y luego haz **una** llamada a AskUserQuestion con **exactamente tres** preguntas. Cada pregunta debe entenderse por sí sola: nombra la fase y cita lo que tomaste del roadmap en el texto de la pregunta.

1. **Alcance** (header `Scope`): el objetivo y los entregables de la fase según el roadmap. Opciones como: aceptar tal como está / reducir a una porción más delgada (indica qué recortarías) / agregar algo que el roadmap implica (indica qué). Menciona lo que listarás como fuera de alcance.
2. **Decisiones clave** (header `Decisions`): una o dos de las decisiones abiertas más importantes para esta fase que la constitución no resuelve (forma del modelo de datos, patrón de UI, librería, frontera de la API). Ofrece opciones concretas, con la recomendada primero y marcada con `(Recommended)`.
3. **Validación** (header `Validation`): cómo se demuestra que la fase está terminada. Ofrece los niveles de prueba que soporta el stack tecnológico (unitarias, de integración, E2E), qué checks de CI deben pasar y si se necesitan checks manuales (por ejemplo, viewport móvil). Usa `multiSelect: true`.

No hagas preguntas de seguimiento. Todo lo que las respuestas dejen abierto pasa a ser `TBD` en la especificación.

## Paso 4: Crear la rama

1. Ejecuta `git status`. Si el árbol de trabajo tiene cambios sin commitear que no están relacionados con este skill, detente y pregunta al usuario cómo proceder.
2. Haz fetch y crea la rama desde la rama base indicada en `tech-stack.md` (por defecto `main`):
   ```bash
   git fetch origin
   git switch -c <branch> origin/<base>
   ```
   Nombra la rama según `tech-stack.md`; si no define convención, usa `feature/<feature>`.
   Si el repositorio no tiene remoto o aún no tiene commits, detente y díselo al usuario; este skill necesita un remoto de GitHub.

## Paso 5: Escribir los tres archivos

Crea `specs/YYYY-MM-DD-<feature>/` y escribe:

### requirements.md

```markdown
# <Título de la fase>: Requisitos

Roadmap: Fase <N> en `specs/roadmap.md`
Vínculo con la misión: <qué objetivo o usuario de la misión atiende>

## Objetivo
<una o dos frases>

## Historias de usuario
- Como <usuario de mission.md>, quiero <capacidad> para <beneficio>.

## Criterios de aceptación
- [ ] AC1: <resultado observable y verificable>
- [ ] AC2: ...

## Decisiones clave
- <decisión>: <elección> (<por qué, o "decisión del usuario">)

## Dentro del alcance
- ...

## Fuera del alcance
- ...

## Preguntas abiertas
- TBD: ...
```

### plan.md

Divide el trabajo en tareas pequeñas y ordenadas. **Cada tarea de funcionalidad `F<n>` va seguida inmediatamente de su tarea de prueba `T<n>`**, que indica el nivel de prueba y los criterios de aceptación que cubre. Las tareas de configuración o mantenimiento que cambien el comportamiento también llevan tarea de prueba; las tareas puramente de documentación no.

```markdown
# <Título de la fase>: Plan

Rama: `<branch>` → PR hacia `<base>`
Stack: <tomado de tech-stack.md>

## Tareas
- [ ] F1: <tarea de funcionalidad>
  - [ ] T1: <tarea de prueba>: prueba <unit|integration|e2e> que cubre AC1 con <herramienta>
- [ ] F2: ...
  - [ ] T2: ...

## Dependencias y orden
- ...

## Riesgos
- ...
```

### validation.md

```markdown
# <Título de la fase>: Validación

## Matriz de pruebas
| Criterio de aceptación | Tarea de prueba | Nivel | Herramienta |
|------------------------|-----------------|-------|-------------|
| AC1 | T1 | unit | <herramienta> |

## Puertas de CI (GitHub Actions)
El PR permanece en borrador hasta que todas estas pasen:
- [ ] <nombre del workflow / job>: <qué ejecuta>

## Checks manuales
- [ ] ...

## Definición de terminado
- Todos los criterios de aceptación cumplidos y cubiertos por pruebas que pasan
- CI en verde en el PR
- Revisión según `tech-stack.md`
- Entregables de la Fase <N> marcados en `specs/roadmap.md` cuando se haga merge del PR de implementación
```

### Verificar el emparejamiento antes de hacer commit

Vuelve a leer `plan.md` y confirma que:
- cada `F<n>` tiene un `T<n>` directamente debajo,
- cada criterio de aceptación de `requirements.md` aparece en la matriz de pruebas de `validation.md`,
- cada tarea de prueba de la matriz existe en `plan.md`.

Corrige cualquier brecha antes de continuar.

## Paso 6: Commit, push y abrir el PR en borrador

1. Haz commit únicamente de la nueva carpeta de especificación:
   ```bash
   git add specs/YYYY-MM-DD-<feature>/
   git commit -m "docs(spec): add spec for phase <N> <feature>"
   git push -u origin <branch>
   ```
2. Revisa la puerta de CI:
   - Lista `.github/workflows/` en la rama. Si no hay workflows, abre el PR de todos modos, pero dile al usuario que la CI no está configurada (salvo que esta fase sea la que la configura), por lo que nada condiciona el PR todavía.
   - Si `gh` puede leerlo, verifica que `<base>` exija checks de estado: `gh api repos/{owner}/{repo}/branches/<base>/protection --jq '.required_status_checks.contexts'`. Si no los exige, o la llamada falla, díselo al usuario para que active la protección de rama. No cambies la configuración del repositorio por tu cuenta.
3. Abre el PR como borrador:
   ```bash
   gh pr create --draft --base <base> --head <branch> \
     --title "spec: Phase <N> <phase title>" \
     --body-file <archivo del cuerpo>
   ```
   El cuerpo: un resumen de una línea, enlaces a los tres archivos, la lista de criterios de aceptación, las puertas de CI de `validation.md` y una nota indicando que el PR permanece en borrador hasta que la CI pase y la especificación sea revisada.
4. Ejecuta `gh pr checks <pr> --watch` y reporta el resultado. No marques el PR como listo y nunca hagas merge.

## Paso 7: Cierre

Dile al usuario:
- la fase especificada, la rama y la URL del PR,
- los resultados de los checks de CI (o que no existen workflows / no hay checks requeridos),
- cada `TBD` que quedó en los tres archivos.
