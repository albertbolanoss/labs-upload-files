# Hoja de ruta

## Cómo se entrega el trabajo

Cada elemento se construye en su propia rama `<type>/<ID>-<slug>` creada desde `main`, se abre como
pull request hacia `main` y se integra (mediante rebase, eliminando la rama) solo después de que el
pipeline de CI pase y haya una revisión aprobatoria. Nunca se hace commit directamente en `main`.
Las reglas de ramas, revisión y pipeline están en `tech-stack.md`.

La hoja de ruta no tiene fechas: las fases se ordenan por dependencia, y VISION.md no fija plazos.
Cada fase deja `main` funcionando, publicable y en verde.

## Primera versión (v1)

v1 permite a un desarrollador añadir la carga de documentos a un sitio web corporativo, para uno o
más casos de uso, en como máximo 2 horas y sin implementar ninguna validación de seguridad. Un
archivo PDF, DOCX u ODT se acepta solo cuando su tipo real, tamaño, tiempo de carga, nombre,
estructura de paquete y contenido superan todas las validaciones incorporadas; cada caso de uso
ajusta solo sus propios parámetros; y cada archivo, aceptado o rechazado, termina con un resultado
estandarizado y una entrada en el registro.

## Fase 0: Cimientos

Objetivo: un paquete vacío pero publicable, con pruebas y CI en funcionamiento.

- [ ] Estructura del paquete y herramientas: TypeScript estricto, build del paquete, `engines` con
      la versión mínima de Node.js, formato de módulos, Vitest, ESLint, Prettier (cierra los `TBD`
      de versión de Node, formato de módulos y herramienta de build en `tech-stack.md`)
- [ ] Pipeline de CI en GitHub Actions para pull requests hacia `main`: comprobación de lint y
      formato, comprobación de tipos y build, suites de Vitest con el umbral de cobertura del 90% de
      líneas y ramas, auditoría de vulnerabilidades de dependencias
- [ ] Protección de la rama `main`: sin commits directos, checks obligatorios, una revisión
      aprobatoria
- [ ] Workflow de publicación en etiquetas `v*` que construye y publica en el registro privado, y el
      registro elegido (cierra el `TBD` del registro), verificado con una versión preliminar
- [ ] Base de fixtures: una carpeta de fixtures versionada y generadores que crean archivos
      demasiado grandes y bombas de descompresión en tiempo de prueba

Criterios de salida: CI se ejecuta en cada pull request hacia `main` y bloquea la integración cuando
falla algún check; una versión preliminar etiquetada se publica en el registro privado; los
generadores de fixtures producen un archivo demasiado grande y una bomba de descompresión dentro de
una prueba.

## Fase 1: Un caso de uso PDF, de extremo a extremo

Objetivo: un sitio puede aceptar la carga de un PDF para un caso de uso y obtener un resultado sobre
el que puede actuar.

- [ ] API pública: el sitio construye un validador para un caso de uso a partir de un objeto de
      parametrización pasado en código; la parametrización se valida antes de usarse, y una inválida
      hace que su caso de uso no acepte ningún archivo e informa qué parámetro corregir
- [ ] Tipo real a partir del contenido: aceptar solo un archivo cuyo tipo real sea PDF, y rechazar
      uno cuya extensión, tipo declarado y tipo real no coincidan los tres
- [ ] Tamaño máximo aplicado sobre los bytes realmente recibidos, rechazando en cuanto se supera sin
      recibir el resto, sea cual sea el tamaño que declaró quien envía
- [ ] Almacenamiento seguro: un nombre generado dentro del destino del caso de uso, ninguna carga
      sobrescribe a otra, los bytes almacenados son exactamente los bytes recibidos, y nada está
      disponible en el destino antes de que se hayan superado todas las validaciones
- [ ] Resultado y registro: un archivo aceptado devuelve un identificador, el nombre original
      normalizado y la huella criptográfica de su contenido; un archivo rechazado devuelve un motivo
      estandarizado sin detalle interno; cada archivo se registra a través del logger del host con su
      resultado, su motivo y su caso de uso

Criterios de salida: un PDF legítimo se acepta y se almacena con su identificador, nombre normalizado
y huella criptográfica; un ejecutable renombrado a `.pdf`, un PDF demasiado grande y un archivo cuyo
tipo declarado no coincide con su contenido se rechazan cada uno con el motivo estandarizado
esperado; una validación que no puede completarse rechaza el archivo; todo ello cubierto por
pruebas.

## Fase 2: Seguridad del nombre original

Objetivo: nada de lo que quien envía ponga en el nombre de un archivo puede afectar a dónde ni cómo
se almacena un archivo, ni a lo que se registra.

- [ ] Rechazar un archivo cuyo nombre original contenga caracteres de control o caracteres de
      formato invisibles (byte nulo, anulación de texto bidireccional, ancho cero)
- [ ] Conservar el nombre original solo como dato, normalizado a una única forma de normalización
      Unicode, de modo que dos nombres que se ven iguales pero usan secuencias Unicode distintas se
      registren de forma idéntica
- [ ] Pruebas que demuestren que ningún nombre original, por malicioso que sea (rutas relativas o
      absolutas), almacena un archivo fuera de su destino, y que dos cargas que comparten nombre
      original producen dos archivos distintos sin que ninguno sobrescriba al otro

Criterios de salida: cada fixture de nombre hostil se rechaza con su motivo estandarizado, un nombre
escrito de dos formas distintas se registra una sola vez, y ninguna prueba escribe un byte fuera del
destino.

## Fase 3: Cargas acotadas en el tiempo

Objetivo: una carga que se detiene o se alarga se corta en lugar de mantener ocupado el servidor.

- [ ] Tiempo máximo de inactividad: una carga que deja de enviar datos durante más tiempo que el
      parámetro se interrumpe y se rechaza
- [ ] Tiempo máximo total de carga: una carga que no termina dentro del parámetro se interrumpe y se
      rechaza
- [ ] Arnés de pruebas mínimo con servidor HTTP, que ejercita los dos límites de tiempo y el rechazo
      anticipado por tamaño de la Fase 1 sobre una petición real

Criterios de salida: una carga detenida y una carga demasiado larga se interrumpen y se rechazan con
su motivo estandarizado sobre HTTP real, y ninguna deja un archivo parcial en el destino.

## Fase 4: Un PDF que no lleva nada activo

Objetivo: solo se aceptan PDF inertes, y su inspección nunca puede agotar el servidor.

- [ ] Rechazar un PDF con JavaScript, con acciones que se ejecutan automáticamente o lanzan
      programas, o con contenido ofuscado para ocultarlas
- [ ] Rechazar un archivo que es válido como dos formatos a la vez (un políglota, por ejemplo PDF y
      ZIP), y un PDF cifrado o protegido con contraseña cuyo contenido no se puede inspeccionar
- [ ] Acotar el análisis con los parámetros de tiempo y memoria máximos: un análisis que supera un
      límite se detiene y su archivo se rechaza, mientras las demás cargas se siguen atendiendo con
      normalidad
- [ ] Aceptar un PDF cuyos únicos enlaces son hipervínculos que el lector debe pulsar

Criterios de salida: cada fixture de PDF hostil se rechaza con el motivo estandarizado esperado, un
PDF benigno con hipervínculos pulsables se acepta, y un análisis que supera sus límites solo afecta a
su propio archivo.

## Fase 5: DOCX y ODT, estructura desempaquetada de forma segura

Objetivo: un paquete Word u OpenDocument se identifica y se desempaqueta sin confiar en nada de su
interior.

- [ ] Tipo real a partir del contenido para DOCX y ODT, rechazando un paquete al que le falta la
      estructura completa de su formato, y uno que esté cifrado o protegido con contraseña
- [ ] Límites de descompresión comprobados mientras se descomprime, sobre los datos realmente
      producidos y no sobre los tamaños declarados dentro del paquete: número máximo de entradas,
      tamaño máximo descomprimido, relación de compresión máxima
- [ ] Rechazar un paquete con entradas cuyas rutas lleven fuera del paquete, o con enlaces
      simbólicos
- [ ] Parametrización ampliada con el grupo de descompresión, por tipo de documento

Criterios de salida: una bomba de descompresión se rechaza sin llegar a descomprimirse por completo;
un paquete incompleto, uno cifrado, una entrada con recorrido de rutas y una entrada con enlace
simbólico se rechazan cada uno con su motivo estandarizado; un DOCX legítimo y un ODT legítimo llegan
a la inspección de contenido.

## Fase 6: Un DOCX u ODT que no lleva nada activo

Objetivo: los archivos Word y OpenDocument se aceptan solo cuando nada en ellos se ejecuta o se
carga por sí solo.

- [ ] Rechazar macros, objetos incrustados de otras aplicaciones y recursos externos que se cargan
      por sí solos (plantillas remotas, imágenes, marcos)
- [ ] Analizar el XML del paquete sin resolver entidades externas, y rechazar un documento cuyo XML
      intente cargar referencias a archivos o direcciones fuera de él, sin resolverlas
- [ ] Aceptar un DOCX legítimo y un ODT legítimo, incluido uno cuyos únicos enlaces son hipervínculos
      que el lector debe pulsar

Criterios de salida: cada fixture de DOCX y ODT hostil se rechaza con el motivo estandarizado
esperado, un documento benigno de cada tipo se acepta y se almacena, y ninguna prueba resuelve una
referencia que apunte fuera de un documento.

## Fase 7: Parametrización entre casos de uso

Objetivo: un sitio ejecuta varios casos de uso, cada uno validado con sus propios parámetros, y una
parametrización defectuosa falla de forma cerrada.

- [ ] Superficie completa de parametrización por caso de uso: tipos aceptados, tamaño y tiempo,
      descompresión por tipo, límites de análisis, destino de almacenamiento
- [ ] Dos casos de uso en el mismo sitio con distintos tipos aceptados o tamaños: cada archivo se
      valida con la parametrización de su propio caso de uso y de ningún otro, y un parámetro
      modificado se aplica a las cargas siguientes de ese caso de uso
- [ ] Validación completa de la parametrización: una parametrización que acepta un tipo que no es un
      documento soportado, o que fija un límite negativo o ilimitado, no se aplica; su caso de uso no
      acepta ningún archivo y el desarrollador sabe qué parámetro corregir
- [ ] Pruebas que demuestren que ninguna parametrización válida desactiva una validación de
      seguridad: un archivo con contenido activo, un archivo cifrado y un archivo cuyo tipo real no es
      un documento soportado se rechazan con cualquier parametrización
- [ ] La lista de motivos de rechazo estandarizados finalizada y documentada, incluido qué detalle
      adicional queda solo en el registro (responde a una pregunta abierta de VISION.md)

Criterios de salida: dos casos de uso en un mismo sitio aceptan archivos distintos a partir del
mismo conjunto de entrada, una parametrización inválida no acepta nada y nombra su parámetro
defectuoso, y ninguna parametrización de la matriz de pruebas deja pasar un archivo hostil.

## Fase 8: Publicación de la primera versión

Objetivo: v1 entregada.

- [ ] Guía de integración: añadir un caso de uso en como máximo 2 horas, con la referencia de
      parametrización y la referencia de motivos de rechazo
- [ ] Endurecimiento de la versión: todo el corpus hostil en verde, el umbral de cobertura cumplido,
      la auditoría de dependencias limpia y la superficie de la API publicada revisada
- [ ] Las preguntas abiertas de VISION.md de las que depende v1, respondidas en el propio VISION.md:
      valores por defecto de los parámetros y si todo parámetro debe configurarse, valores máximos que
      ninguna parametrización puede superar, retención de los archivos rechazados y del registro, si
      se rechazan los PDF con adjuntos incrustados o formularios, y el objetivo de integración de 2
      horas
- [ ] Etiqueta `v1.0.0`, publicada en el registro privado por el workflow de publicación

Criterios de salida: un desarrollador que no construyó la librería integra un nuevo caso de uso en
como máximo 2 horas usando solo la guía; `v1.0.0` se instala desde el registro privado; cada
criterio de «Cómo sabremos que funciona» de VISION.md dentro del alcance de v1 está cubierto por una
prueba que pasa.

## Más allá de la primera versión

Pospuesto en VISION.md › Fuera de alcance como «más adelante», todavía sin fases:

- Descargar, reemplazar o eliminar archivos
- Verificar la huella criptográfica de un archivo antes de cada uso
- Análisis antivirus y estados de cuarentena
- Cuotas por usuario final, en número de archivos y bytes por periodo de tiempo
- Limpiar documentos reconstruyéndolos sin su contenido activo
- Más tipos, cada uno con las validaciones y parámetros propios de su formato: imágenes, SVG, CSV,
  hojas de cálculo, presentaciones, archivos comprimidos genéricos y Apple Pages (`.pages`)
- Componentes de interfaz reutilizables para los sitios, como un selector de archivos o una pantalla
  de carga
- Adaptadores de la librería para frameworks web (pospuestos en `tech-stack.md`)
