---
name: create-constitution
description: Inicializa la constitución de un proyecto (specs/mission.md, specs/tech-stack.md, specs/roadmap.md) a partir de VISION.md. Juntos, estos tres archivos son la constitución; no existe un CONSTITUTION.md aparte. Usar solo cuando el usuario lo invoque directamente.
disable-model-invocation: true
---

# Create Constitution

Escribe la constitución del proyecto como tres archivos en `specs/`:

| Archivo | Propósito |
|---------|-----------|
| `specs/mission.md` | Por qué existe el proyecto, a quién sirve, qué significa el éxito y qué queda fuera de alcance |
| `specs/tech-stack.md` | Lenguajes, frameworks, decisiones de datos e infraestructura, **herramientas de pruebas**, **CI/CD** y el flujo de trabajo con git |
| `specs/roadmap.md` | Fases pequeñas y ordenadas hasta la primera versión, incluyendo **configuración de pruebas y CI/CD** y cómo el trabajo pasa de una rama a un PR fusionado |

Estos tres archivos **son** la constitución. Nunca crees un `CONSTITUTION.md` ni ningún otro archivo de resumen o índice.

## Reglas básicas

- **VISION.md es la única fuente de verdad.** Cada afirmación en los tres archivos debe provenir de VISION.md o de una respuesta que el usuario haya dado en esta sesión. Nunca inventes objetivos, usuarios, tecnologías, fechas, métricas ni hitos.
- **Confirma el alcance con AskUserQuestion antes de escribir cada archivo.** Haz la pregunta una vez por archivo, justo antes de escribirlo. No agrupes los tres archivos en una sola confirmación, y no escribas un archivo hasta que sus preguntas tengan respuesta.
- **Los vacíos se preguntan, no se adivinan.** Si VISION.md guarda silencio o es vago sobre algo que un archivo necesita, pregunta. Si el usuario deja el punto abierto, escribe `TBD` con una nota de una línea sobre lo que está sin decidir, en lugar de completarlo tú.
- **Las pruebas y el CI/CD son obligatorios** en `tech-stack.md` y `roadmap.md`. Pregunta por ellos aunque VISION.md no diga nada al respecto.
- **Nunca hagas commit directamente en `main`.** Esta skill solo escribe archivos; no hace commits. Registra en la constitución el flujo acordado de ramas y PRs, y si el usuario te pide hacer commit después, hazlo en una rama de funcionalidad según ese flujo.

## Paso 1: Localizar y leer VISION.md

1. Busca `specs/VISION.md` y luego `VISION.md` en la raíz del repositorio. Si ninguno existe, detente y explica al usuario que esta skill necesita un VISION.md del que partir.
2. Léelo completo. Haz una lista privada de lo que afirma y de lo que deja abierto, para cada uno de estos puntos: misión/propósito, usuarios objetivo, problemas que resuelve, criterios de éxito, no objetivos, tecnologías, pruebas, CI/CD, flujo de trabajo con git, fases/hitos.
3. Verifica si alguno de los tres archivos de destino ya existe. Si existe, pregunta con AskUserQuestion si debes sobrescribirlo, fusionarlo con su contenido o omitirlo. Nunca sobrescribas en silencio.

## Paso 2: mission.md

Usa AskUserQuestion para confirmar el alcance. Muestra en el texto de la pregunta lo que tomaste de VISION.md (la pregunta debe poder entenderse por sí sola) y pregunta por los vacíos. Preguntas típicas:

- ¿Es correcta esta declaración de misión, extraída de VISION.md? (opciones: aceptar / ajustar)
- ¿Quiénes son los usuarios principales? (solo si VISION.md es vago o lista varios)
- ¿Qué queda fuera de alcance por ahora? (ofrece los no objetivos que VISION.md implique, si los hay)
- ¿Cómo se medirá el éxito? (solo si VISION.md no lo dice)

Luego escribe `specs/mission.md`:

```markdown
# Misión

## Propósito
<una o dos oraciones>

## Usuarios objetivo
- ...

## Problemas que resolvemos
- ...

## Criterios de éxito
- ...

## No objetivos
- ...
```

Omite cualquier sección que no tenga contenido de VISION.md ni respuesta del usuario, o márcala como `TBD`, según lo que prefiera el usuario.

## Paso 3: tech-stack.md

Usa AskUserQuestion para confirmar el alcance. Cubre estas dimensiones, omitiendo una pregunta solo cuando VISION.md la responda de forma inequívoca (aun así, menciona la decisión en otra pregunta para que el usuario la vea):

1. **Stack principal:** lenguaje(s), frameworks, runtime, almacenamiento de datos, destino de hosting/despliegue.
2. **Herramientas de pruebas (obligatorio):** framework de pruebas unitarias, herramientas de integración o end-to-end, expectativas de cobertura. Ofrece como opciones las alternativas convencionales para el stack.
3. **CI/CD (obligatorio):** confirma el valor por defecto, **GitHub Actions**, poniendo "GitHub Actions (Recomendado)" como primera opción. Pregunta también qué ejecuta el pipeline (por ejemplo lint, pruebas, build, despliegue) y con qué disparadores (push a una rama de funcionalidad, PR hacia `main`, fusión en `main`).
4. **Flujo de trabajo con git (obligatorio):** entrevista al usuario sobre ramas y pull requests. `main` está protegida: no se hacen commits directos. Pregunta por:
   - Convención de nombres de ramas (por ejemplo `feature/<nombre-corto>`, `feat/<id-issue>-<slug>`, `fix/...`)
   - De qué se crea una rama (`main`, o una rama `develop`)
   - Requisitos del PR: número de revisiones, CI aprobado como requisito, spec o issue vinculado
   - Estrategia de fusión: squash, merge commit o rebase
   - Si las ramas se eliminan después de fusionarse

AskUserQuestion acepta como máximo 4 preguntas por llamada, así que usa dos o tres llamadas aquí si hace falta. Luego escribe `specs/tech-stack.md`:

```markdown
# Stack Tecnológico

## Núcleo
| Capa | Elección | Notas |
|------|----------|-------|
| Lenguaje | ... | ... |
| Framework | ... | ... |
| Datos | ... | ... |
| Hosting | ... | ... |

## Pruebas
- Unitarias: ...
- Integración / E2E: ...
- Cobertura: ...

## CI/CD
- Plataforma: GitHub Actions
- Pipeline: ...
- Disparadores: ...

## Flujo de trabajo con git
- `main` está protegida; nunca hagas commit directamente en ella.
- Ramas: ...
- Pull requests: ...
- Estrategia de fusión: ...
```

## Paso 4: roadmap.md

El roadmap cubre solo el camino hacia la **primera versión**. Divídelo en **fases pequeñas**, cada una de las cuales termina en el lanzamiento de la primera versión. El trabajo posterior a la primera versión va en una breve lista "Más allá de la primera versión", sin fases.

Qué cuenta como una fase pequeña:
- Entrega una porción coherente y demostrable de valor. Elige un corte vertical fino en lugar de una capa horizontal ("el usuario puede registrarse e iniciar sesión", no "construir la capa de base de datos").
- Cabe en un puñado de ramas de funcionalidad y PRs, no en decenas.
- Deja `main` funcionando y lista para publicarse, con pruebas y CI en verde.
- Tiene entre 2 y 5 entregables y criterios de salida claros. Si una fase necesita más, divídela.

Antes de preguntar, redacta tú las fases a partir de VISION.md: decide qué debe contener la primera versión y luego divídela en fases pequeñas en orden de dependencia. Después usa AskUserQuestion para confirmar el alcance:

- **Qué incluye la primera versión:** las capacidades que tomaste de VISION.md como mínimo para la primera versión. Pregunta qué agregar, quitar o aplazar para después de la primera versión.
- **La división en fases:** las fases redactadas, en orden, con una meta de una línea cada una. Pregunta si el orden, el corte y el tamaño son correctos, o si alguna fase debe dividirse o combinarse.
- **Configuración de pruebas y CI/CD (obligatorio):** dónde va en el roadmap. Recomienda Fase 0 / fundación, antes del trabajo de funcionalidades.
- Fechas objetivo solo si VISION.md menciona plazos; si no, pregunta si el roadmap debe quedar sin fechas.

Luego escribe `specs/roadmap.md`:

```markdown
# Roadmap

## Cómo se entrega el trabajo
Cada elemento se construye en su propia rama según el flujo de tech-stack.md, se abre como pull request hacia `main` y se fusiona solo después de que el CI pase y la revisión esté completa. Nada se confirma directamente en `main`.

## Primera versión (v1)
<una o dos oraciones: qué permite hacer la v1 a los usuarios>

## Fase 0: Fundación
Meta: un proyecto vacío pero listo para publicarse, con pruebas y CI configurados.
- [ ] Repositorio y protección de rama en `main`
- [ ] Framework de pruebas configurado (<herramientas de tech-stack.md>)
- [ ] Pipeline de CI en GitHub Actions ejecutando <verificaciones>
Criterios de salida: el CI se ejecuta en cada PR y bloquea la fusión cuando falla.

## Fase 1: <corte pequeño>
Meta: <una línea>
- [ ] <entregable>
- [ ] <entregable>
Criterios de salida: <resultado observable y verificable>

## Fase 2: <corte pequeño>
...

## Fase N: Lanzamiento de la primera versión
Meta: v1 publicada.
- [ ] <endurecimiento para publicación, documentación, despliegue>
- [ ] Etiquetar `v1.0.0`
Criterios de salida: <qué significa que la v1 está terminada>

## Más allá de la primera versión
- <elementos aplazados, sin fases>
```

## Paso 5: Cierre

1. Indica al usuario qué archivos se escribieron y enumera cada `TBD` que quedó, para que sepa qué aún debe decidir.
2. No hagas commit. Si el usuario te lo pide, primero crea una rama de funcionalidad con el nombre según el flujo acordado (por ejemplo `docs/constitution`), haz el commit ahí y ofrece abrir un PR hacia `main`. Nunca hagas commit en `main`.