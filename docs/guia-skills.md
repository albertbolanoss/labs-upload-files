# Guía: cómo escribir una skill adecuada

Este proyecto usa tres skills encadenadas, cada una con una sola responsabilidad:

```
/create-vision    →  specs/VISION.md           (qué y por qué, lo escribe el usuario)
/create-constitution → mission.md, tech-stack.md, roadmap.md   (cómo, a grandes rasgos)
/feature-spec  →  specs/YYYY-MM-DD-<feature>/  (cómo, fase por fase)
```

## 1. Anatomía

```
.claude/skills/<nombre>/
├── SKILL.md            # obligatorio: frontmatter + instrucciones
└── references/         # opcional: material que Claude lee solo cuando lo necesita
    └── *.md
```

Solo `SKILL.md` se carga como skill. Los demás archivos no se leen a menos que `SKILL.md` diga cuándo leerlos.

### Frontmatter

| Campo | Para qué |
|-------|----------|
| `name` | Igual al nombre de la carpeta, kebab-case. Es el `/comando`. |
| `description` | Qué hace **y cuándo** usarla, en 2–4 frases. Es lo único que Claude ve antes de cargarla, así que decide si se activa. Nombra entradas, salidas y la skill anterior/siguiente. |
| `disable-model-invocation: true` | Solo se ejecuta si el usuario escribe `/nombre`. Úsalo en skills que escriben archivos, hacen commits o abren PRs. |
| `argument-hint` | Lo que el usuario puede escribir después del comando, p. ej. `"[review]"`. |
| `allowed-tools` | Opcional: limita las herramientas que la skill puede usar. |

## 2. Estructura del cuerpo

Las skills que funcionan bien siguen este orden:

1. **Una frase de objetivo** y una tabla de los archivos que produce o lee.
2. **Ground rules**: las reglas que no se rompen nunca (fuente de verdad, no inventar, no hacer commit en `main`, qué archivos puede tocar). Pocas y absolutas.
3. **Pasos numerados**, cada uno con una acción verificable. Primero leer y localizar, luego preguntar, luego escribir.
4. **Plantillas de salida** exactas, para que el resultado sea igual en cada ejecución.
5. **Un paso de verificación** antes de terminar (la skill comprueba su propio trabajo).
6. **Cierre**: qué se hizo, qué quedó `TBD`, cuál es el siguiente paso.

## 3. Principios

- **Una skill, un trabajo.** Si la descripción necesita "y además", son dos skills.
- **Fuente de verdad explícita.** Di de dónde sale cada dato (un archivo, o una respuesta del usuario en la sesión) y prohíbe inventar.
- **Los vacíos se preguntan.** Si el usuario no decide, se escribe `TBD: <qué falta>`, nunca un valor inventado.
- **Las preguntas deben entenderse solas.** Cita en la pregunta lo que leíste; el usuario puede no ver el resto de la conversación.
- **Divulgación progresiva.** `SKILL.md` corto (menos de ~200 líneas); reglas largas, ejemplos y plantillas en `references/`, con la indicación de cuándo leerlos.
- **Criterios verificables.** "Revisa que cada F<n> tenga un T<n>" se puede comprobar; "asegúrate de que quede bien" no.
- **Archivos existentes.** Nunca sobrescribir en silencio: preguntar si sobrescribir, fusionar u omitir.
- **Acciones con efectos.** Commits, push y PRs solo en ramas, nunca en `main`, y nunca hacer merge.
- **Encadenamiento.** La salida de una skill tiene la forma que la siguiente espera (las secciones de VISION.md coinciden con las de `mission.md`).

## 4. Cómo probar una skill

1. Ejecútala con casos reales: archivo vacío, archivo bueno, archivo con errores conocidos.
2. Comprueba que dos ejecuciones con la misma entrada dan resultados equivalentes.
3. Comprueba que no inventa: todo lo escrito debe poder rastrearse a la entrada o a una respuesta.
4. Cuando falle, corrige la instrucción que permitió el fallo, no solo el resultado.

## 5. Evaluación de las skills actuales

### `create-vision` (nueva): cubre la necesidad

Antes no existía ninguna skill para escribir VISION.md: `create-constitution` lo **consume** pero no ayuda a escribirlo ni comprueba su calidad. `create-vision`:

- busca VISION.md en `specs/` y en la raíz; si falta o está vacío, explica SDD y los lineamientos (`references/guidelines.md`) y te deja elegir cómo empezar: plantilla con pistas, pegar tu idea en bruto para ordenarla por secciones, o entrevista guiada;
- si tiene contenido, hace una ronda de revisión cada vez que la pides: checklist de requisitos, hallazgos por regla (`references/rules.md`: E1–E10 errores, W1–W7 avisos) y veredicto PASS/FAIL;
- guarda cada ronda en `specs/VISION.review.md`, para numerar las rondas entre sesiones y detectar errores repetidos (con mini lección);
- al aprobar, muestra tu progreso por regla y te manda a `/create-constitution` con las preferencias técnicas que se sacaron de la visión;
- sin `disable-model-invocation`: también se activa si pides "revisa mi visión" sin escribir el comando, porque solo toca VISION.md y su log.

### `create-constitution`: buena, con tres mejoras recomendadas

Bien: fuente de verdad clara, una confirmación por archivo, `TBD` en vez de inventar, pruebas y CI obligatorios, no hace commits, plantillas exactas.

Mejoras:
1. **No detecta un VISION.md vacío.** El paso 1 solo se detiene si el archivo no existe. Hoy `specs/VISION.md` existe con 0 bytes, así que la skill seguiría y lo preguntaría todo. Añadir: "Si VISION.md está vacío o solo tiene encabezados, detente y sugiere `/create-vision`".
2. **El paso 1 busca tecnologías, CI y git workflow en VISION.md.** Con la regla "VISION = qué", eso solo debería aparecer como restricción con fuente. Aclarar que la tecnología en VISION.md se trata como restricción, y lo demás se pregunta.
3. **`traducion.md`**: tiene el mismo frontmatter `name:` que la skill y el nombre tiene una errata (`traduccion`). No se carga como skill, pero confunde. Moverlo a `docs/` o quitarle el frontmatter.

### `feature-spec`: buena

Bien: localiza la siguiente fase de forma verificable, una sola ronda de preguntas, cada tarea con su prueba, comprobación cruzada antes del commit, PR en borrador, nunca hace merge.

Detalles menores: `gh pr checks --watch` puede quedarse esperando mucho tiempo si no hay workflows; conviene saltarlo cuando `.github/workflows/` no existe.
