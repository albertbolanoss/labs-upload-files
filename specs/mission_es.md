# Misión

`specs/VISION.md` es la fuente de verdad sobre qué hace la librería y por qué. Este archivo la
resume; donde ambos discrepen, prevalece VISION.md, que debe modificarse primero.

## Propósito

labs-upload-files es una librería que los sitios web corporativos incorporan para recibir documentos
(PDF, DOCX, ODT) de sus usuarios finales. Las buenas prácticas de seguridad vienen incorporadas y
siempre se aplican; cada caso de uso solo ajusta sus parámetros, sin modificar el código de la
librería. Todo archivo aceptado es realmente del tipo que dice ser, no contiene contenido activo,
respeta la parametrización de su caso de uso y se almacena sin que su nombre ni su contenido puedan
afectar al servidor.

## Usuarios objetivo

- **Desarrollador** (principal, y el único que usa la librería directamente): integra la carga de
  documentos en un sitio web corporativo. Necesita hacerlo de forma más rápida y reutilizable, con
  la garantía de que se siguen las buenas prácticas de seguridad, ajustando a cada caso de uso los
  valores configurables de esas prácticas: los tipos de documento aceptados, los tamaños máximos,
  los tiempos de carga.
- **Usuario final** (afectado): la persona a la que un sitio permite cargar documentos, con el rol
  que ese sitio le dé (candidato, cliente, proveedor); la librería no conoce ese rol ni depende de
  él. Necesita que un documento legítimo se acepte y que, cuando uno se rechace, el sitio pueda
  mostrarle un motivo.
- **Quien abre un archivo aceptado** (afectado): las personas y herramientas (visores, procesadores
  de texto, procesos automatizados de datos) que abren los documentos almacenados. Necesita que
  ningún archivo que abra lleve contenido activo, sin tener que validarlo.

Cuando la comodidad del desarrollador o del usuario final choca con la protección del servidor y
de quien abre un archivo, gana la protección: ninguna parametrización desactiva una validación de
seguridad, y un `.docm` legítimo se rechaza de todos modos.

Los usuarios finales envían los documentos, pero la librería no les expone nada: el sitio que la
incorpora construye su propia interfaz, no muestra ningún archivo ni nombre que la librería devuelva
sin tratarlo como texto no confiable, y autentica a sus propios usuarios. La librería trata todo
archivo como enviado por un **remitente** (VISION.md › Términos) —un usuario final o cualquiera
que se haga pasar por uno— y desconfía de todo lo que controla el remitente: el contenido, el
nombre, el tipo y el tamaño declarados, y el ritmo de la carga.

## Problemas que resolvemos

- **Cada sitio resuelve la carga por su cuenta.** Los equipos empiezan desde cero o copian código de
  otro proyecto, sin forma de verificar que siga las buenas prácticas de seguridad.
- **Las validaciones habituales son fáciles de engañar.** Comprobar la extensión en el nombre del
  archivo, o el tipo que declara el navegador, no prueba nada: ambos valores los controla quien
  envía el archivo.
- **Riesgo para la infraestructura.** Archivos disfrazados, documentos que se expanden de forma
  desproporcionada al descomprimirse y cargas abusivas (muy grandes o muy lentas) pueden agotar o
  comprometer los servidores.
- **Riesgo para quien abre el archivo.** Un documento puede llevar macros, código o referencias a
  recursos externos que se ejecutan o filtran información al abrirlo; y visores, procesadores de
  texto, procesos automatizados de datos y personas abren archivos que nadie validó.

## Criterios de éxito

Solo los resultados principales. `specs/VISION.md` › «Cómo sabremos que funciona» contiene la lista
completa y autoritativa, agrupada por integración, parametrización, tipo de archivo, tamaño y tiempo,
nombre del archivo, contenido, rechazo por defecto, y resultado y registro.

- **Integración sin reimplementar.** Un desarrollador integra la carga de documentos para un nuevo
  caso de uso, sin implementar ninguna validación de seguridad desde cero, en como máximo **2
  horas**.
- **Sin infraestructura adicional.** La librería se incorpora sin instalar ni operar servicios
  adicionales (antivirus, colas, almacenamiento en la nube): toda validación se resuelve analizando
  el archivo dentro del propio sitio.
- **Parámetros, nunca interruptores.** Cada archivo se valida con la parametrización de su propio
  caso de uso; un parámetro modificado se aplica a las cargas siguientes de ese caso de uso sin tocar
  el código de la librería; ninguna parametrización puede desactivar una validación de seguridad; y
  una parametrización inválida no acepta ningún archivo e indica al desarrollador qué parámetro
  corregir.
- **El contenido decide el tipo.** Un archivo cuyo tipo real no es un documento soportado se rechaza
  diga lo que diga su nombre o su tipo declarado, incluido un ejecutable renombrado a `.pdf`, un
  políglota, un paquete DOCX u ODT incompleto y un documento cifrado cuyo contenido no se puede
  inspeccionar.
- **Ningún contenido activo llega al almacenamiento.** Un PDF con JavaScript o con acciones
  automáticas o que lanzan programas, y un DOCX u ODT con macros, objetos incrustados, entidades
  externas o recursos externos que se cargan solos, se rechazan; un documento cuyos únicos enlaces
  son los que el lector debe pulsar se acepta.
- **Toda carga está acotada.** Los límites de tamaño, tiempo de inactividad, tiempo total de carga,
  descompresión y análisis se aplican mientras el archivo se recibe y se analiza, de modo que un
  archivo demasiado grande o una bomba de descompresión se rechaza sin recibirse ni descomprimirse
  por completo, y las demás cargas se siguen atendiendo con normalidad.
- **El remitente no puede dirigir el almacenamiento.** Los archivos aceptados se almacenan con un
  nombre generado dentro de su destino, ninguna carga sobrescribe a otra, y ningún nombre original,
  por malicioso que sea, coloca un archivo fuera de su destino.
- **El rechazo es el comportamiento por defecto.** Una validación que no se puede completar rechaza
  el archivo, y un archivo queda disponible en su destino solo después de superar todas las
  validaciones.
- **Todo resultado es trazable.** Cada archivo termina aceptado o rechazado; cada rechazo lleva un
  motivo estandarizado que no revela detalles internos; cada archivo aceptado recibe un identificador
  único, su nombre original normalizado y la huella criptográfica de los bytes almacenados; y cada
  archivo, aceptado o rechazado, se registra con su resultado, su motivo y su caso de uso.

## Fuera de objetivos

Solo las exclusiones principales. `specs/VISION.md` › «Fuera de alcance» contiene la lista completa
con el motivo de cada una, e indica cuáles se posponen en lugar de descartarse.

- **No es un servicio.** La librería se incorpora al código propio de cada sitio; no se despliega ni
  se opera por separado (VISION.md › Restricciones: decisión del responsable del proyecto, diciembre
  de 2026).
- **Solo PDF, DOCX y ODT.** `.doc`, `.docm` y `.rtf` quedan excluidos sin más; `.pages`, imágenes,
  SVG, CSV, hojas de cálculo, presentaciones y archivos comprimidos genéricos llegarán más adelante,
  cada uno con las validaciones y parámetros propios de su formato.
- **Solo carga.** No se descargan, reemplazan ni eliminan archivos; no se verifica la huella
  criptográfica de un archivo antes de cada uso; no hay cuotas por usuario final.
- **Rechazar, no reparar.** No se limpian documentos reconstruyéndolos sin su contenido activo, y no
  hay análisis antivirus ni estados de cuarentena.
- **Sin interruptores, sin plano de control central.** Las validaciones de seguridad no se pueden
  activar ni desactivar, y no hay un lugar central para definir reglas ni revisar registros entre
  proyectos: cada sitio configura su propia parametrización y revisa su propio registro.
- **Sin interfaz, sin procesamiento de contenido.** No hay selectores de archivos ni pantallas de
  carga, no se muestran archivos ni nombres a los usuarios finales, y no hay OCR, extracción de
  datos, conversión de formatos, miniaturas ni compresión.
- **No es un sistema de gestión documental.** Sin búsqueda, versionado de archivos, flujos de
  aprobación ni metadatos de negocio.
- **No es la capa de seguridad ni de identidad del sitio.** No autentica ni autoriza a usuarios
  finales, y no sustituye las revisiones de seguridad del resto del sitio.

## Decisiones abiertas

- El objetivo de integración de 2 horas indicado arriba se decidió al redactar este archivo;
  `specs/VISION.md` todavía lo registra como «por definir» y debería actualizarse para que coincida.
- `specs/VISION.md` › «Preguntas abiertas» enumera las decisiones de producto aún abiertas: valores
  por defecto de los parámetros y si todo parámetro debe configurarse, valores máximos que ninguna
  parametrización puede superar, cómo y con qué rapidez llega una corrección de seguridad a los
  sitios que ya usan la librería, la lista de motivos de rechazo estandarizados y qué detalle
  adicional queda solo en el registro, la retención de los archivos rechazados y del registro, y si
  se rechazan los PDF con adjuntos incrustados o formularios.
