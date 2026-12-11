# Stack tecnológico

VISION.md no nombra ninguna tecnología. Cada elección siguiente se decidió al redactar este archivo,
excepto las restricciones marcadas como procedentes de `specs/VISION.md`. Los elementos marcados como
`TBD` (por definir) aún no están decididos.

Restricciones de VISION.md que condicionan estas elecciones:

- El producto es una **librería que cada sitio incorpora a su propio código**, no un servicio que
  haya que desplegar y operar (VISION.md › Restricciones).
- Incorporarla no debe requerir instalar ni operar servicios o infraestructura adicionales: ningún
  motor antivirus, ninguna cola, ningún almacenamiento en la nube (VISION.md › Cómo sabremos que
  funciona › Integración).
- Toda validación de seguridad se resuelve analizando el archivo **dentro del propio sitio**, por lo
  que ninguna validación puede llamar a un servicio externo ni obtener un recurso de la red.

## Núcleo

| Capa | Elección | Notas |
|------|----------|-------|
| Lenguaje | TypeScript, modo estricto | Elegido porque los sitios corporativos que incorporan la librería son TypeScript/Node.js. |
| Entorno de ejecución | Node.js, LTS activa | Versión mínima soportada: `TBD`; debe fijarse en `engines` durante la Fase 0. |
| Framework | Ninguno | El núcleo es agnóstico al framework: no depende de ningún framework web. Los adaptadores (manejador de carga o middleware para un framework concreto) se posponen para después de v1. |
| Empaquetado | Paquete npm publico | Formato de módulos (solo ESM, o dual ESM + CommonJS): `TBD`; depende de lo que puedan importar los sitios consumidores. Herramienta de build: `TBD`; `tsc` emitiendo JavaScript más declaraciones de tipos es la opción mínima. |
| Configuración | Parametrización pasada en código | El sitio construye un validador por caso de uso y le pasa el objeto de parametrización de ese caso de uso; la librería no almacena configuración propia. Cumple «cambiar cualquier parámetro sin modificar el código de la librería». |
| Datos: archivos aceptados | Sistema de archivos local | El destino es un parámetro de cada caso de uso. Sin almacenamiento de objetos y sin abstracción de almacenamiento en v1. |
| Datos: registro de auditoría | El logger de la aplicación anfitriona | La librería emite cada archivo aceptado o rechazado a través del sistema de logs que el sitio ya usa, de modo que el sitio lo revisa donde revisa sus demás logs. Sin base de datos. |
| Alojamiento | Ninguno (librería) | No se despliega ni se opera nada. La única infraestructura es el registro de paquetes indicado abajo. |
| Distribución | Registro de paquetes publico/personal | Los sitios dependen de una versión publicada. Qué registro (GitHub Packages, Azure Artifacts, autoalojado): `TBD`. |

## Pruebas

- **Unitarias:** Vitest. TypeScript y ESM nativos, cobertura v8 integrada.
- **Integración / E2E:** las pruebas de integración ejercitan la API pública de la librería de
  extremo a extremo, pasando archivos completos por la validación hasta el almacenamiento. Una
  prueba mínima con servidor HTTP cubre lo que solo una carga real puede mostrar: rechazar un
  archivo en cuanto supera su tamaño máximo sin recibir el resto, el tiempo máximo de inactividad y
  el tiempo máximo total de carga.
- **Corpus de archivos hostiles:** se versionan como fixtures muestras benignas y pequeñas muestras
  maliciosas (ejecutable renombrado a `.pdf`, políglota PDF/ZIP, DOCX con una entidad externa,
  nombre con una anulación bidireccional, documento cifrado). Los archivos demasiado grandes para
  versionarse (cargas demasiado grandes y bombas de descompresión) se generan en tiempo de prueba
  mediante generadores de fixtures.
- **Cobertura:**
  - Cada validación de seguridad tiene pruebas que envían archivos hostiles y comprueban el rechazo
    con el motivo estandarizado esperado, **y** pruebas que muestran que los documentos legítimos de
    cada tipo soportado la superan, incluido un documento cuyos únicos enlaces son los que el lector
    debe pulsar.
  - Cada criterio de `specs/VISION.md` › «Cómo sabremos que funciona» que implementa una
    funcionalidad está cubierto por al menos una prueba automatizada.
  - 90% de cobertura de líneas **y** de ramas en el núcleo, exigido en CI: el job falla por debajo
    de ese valor.
- **Lint y formato:** ESLint y Prettier, ambos comprobados en CI.

## CI/CD

- **Plataforma:** GitHub Actions.
- **Pipeline en cada pull request hacia `main`:**
  1. Comprobación de lint y formato (ESLint, Prettier).
  2. Comprobación de tipos (`tsc --noEmit`) y build del paquete.
  3. Pruebas unitarias y de integración en Vitest, que fallan por debajo del umbral de cobertura del
     90%.
  4. Auditoría de vulnerabilidades de dependencias.
- **Pipeline de publicación:** un workflow separado, disparado al hacer push de una etiqueta de
  versión `v*`, construye el paquete y lo publica en el registro publico. Hacer push de la etiqueta
  es el acto manual; a partir de ahí la publicación es automática.
- **Disparadores:** pull requests dirigidos a `main` (el pipeline completo) y etiquetas `v*`
  (publicación). Nada se ejecuta en los push a una rama de funcionalidad, y nada más allá de la
  publicación se ejecuta en `main` después de una integración.

## Flujo de trabajo con Git

- `main` está protegida; nunca se hace commit directamente en ella. Todo cambio llega a `main` a
  través de un pull request.
- **Ramas:** `<type>/<ID>-<slug>`, por ejemplo `feat/FR-001-create-vision`. Tipos: `feat`, `fix`,
  `docs`, `chore`. `<ID>` es el identificador del requisito o de la incidencia. Las ramas se crean
  desde `main` y son de corta duración.
- **Pull requests:** se dirigen a `main` y solo pueden integrarse cuando
  - todos los checks de CI obligatorios pasan, y
  - hay al menos una revisión aprobatoria.
- **Estrategia de integración:** rebase and merge: los commits de la rama se reaplican sobre `main`
  sin commit de merge.
- **Después de la integración:** se elimina la rama.
